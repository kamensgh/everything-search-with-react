# Architecture — SearchLab

**Status:** Draft v2
**Companions:** [PRD.md](./PRD.md) · [SEARCH-SPEC.md](./SEARCH-SPEC.md) · [DATA-MODEL.md](./DATA-MODEL.md) · [ROADMAP.md](./ROADMAP.md)

---

## 1. Stack

| Layer | Choice | Why |
| --- | --- | --- |
| Frontend | **React 19 + TypeScript (strict), Vite** | A single-page app is the right shape: this is a public tool, not a content site, and the interesting work is client interaction |
| Routing | **React Router v7**, `useSearchParams` | The URL is the state store; the router is the only thing that touches it |
| Styling | **Tailwind CSS**, CSS variables for theming | Dark by default with a light toggle, tokens in one place |
| Server state | **TanStack Query** | Request dedupe, `placeholderData` to keep previous results on screen, prefetch on intent, cache keyed by canonical state |
| Typeahead | **`use-debounce`** + `AbortController` + a sequence guard | Three separate mechanisms for three separate failures — see SEARCH-SPEC §4.3 |
| Backend | **FastAPI (Python 3.12)**, Pydantic v2 | Typed request models give parameter validation and generated OpenAPI for free; async suits I/O-bound Mongo work |
| Driver | **Motor** (async PyMongo) | Non-blocking, same query API |
| Database | **MongoDB 7** | Pure Mongo search is the constraint the project is built around |
| Testing | **Vitest** + Testing Library, **Playwright**, **pytest** + `testcontainers` | Pipeline builders unit-tested as pure functions; pipelines integration-tested against a real Mongo, never a mock |
| Deployment | Static frontend + containerized API + Mongo Atlas, single region | Cheap, and single-region keeps the latency numbers honest |

**Deliberately not used.** Elasticsearch, Meilisearch, and Atlas Search — they would answer the questions this project exists to ask. Server-side rendering — a public showcase behind no auth does not need SEO badly enough to justify the runtime; that trade is [decision 2](#8-decision-record). A client state library — the URL plus TanStack Query covers all of it.

## 2. Repository layout

```
everything-search-with-react/
├── api/                                  # FastAPI service
│   ├── app/
│   │   ├── main.py                       # app factory, CORS, rate limiter, error handlers
│   │   ├── routers/
│   │   │   ├── search.py                 # GET /api/search
│   │   │   ├── suggest.py                # GET /api/suggest
│   │   │   ├── trending.py               # GET /api/trending
│   │   │   ├── entity.py                 # GET /api/entity/{type}/{id}
│   │   │   └── events.py                 # POST /api/events
│   │   ├── search/                       # ← the heart of the project
│   │   │   ├── params.py                 # Pydantic models for the URL contract
│   │   │   ├── filters.py                # SearchState → Mongo filter documents
│   │   │   ├── scoring.py                # weighted $addFields expression, per profile
│   │   │   ├── pipeline.py               # assembles $match → $addFields → $facet
│   │   │   ├── facets.py                 # facet definitions, disjunctive branch builder
│   │   │   ├── fallback.py               # the zero-result ladder
│   │   │   ├── highlight.py              # snippet generation and escaping
│   │   │   ├── fusion.py                 # reciprocal rank fusion for the global tab
│   │   │   └── explain.py                # explain() capture, sanitization, caching
│   │   ├── models/                       # Pydantic response models
│   │   ├── db.py                         # Motor client, index assertions on startup
│   │   └── limits.py                     # per-IP token bucket
│   └── tests/
├── web/                                  # React app
│   ├── src/
│   │   ├── routes/                       # /search, /entity/:type/:id, /analytics
│   │   ├── search/
│   │   │   ├── url-state.ts              # parse / serialize / canonicalize — mirrors params.py
│   │   │   ├── use-search-state.ts       # the only consumer of useSearchParams
│   │   │   ├── use-search-results.ts     # TanStack Query wrapper
│   │   │   └── use-suggestions.ts        # debounce + abort + sequence guard
│   │   ├── components/
│   │   │   ├── search-box/               # combobox, dropdown, recents, shortcuts
│   │   │   ├── facets/                   # one component per facet kind
│   │   │   ├── results/                  # per-entity cards, highlight, empty, error
│   │   │   ├── panel/                    # "How it works": pipeline, indexes, scoring, timing
│   │   │   └── analytics/                # the light dashboard
│   │   └── lib/                          # events client, formatting, theme
│   └── tests/
├── scripts/
│   ├── seed.py                           # deterministic dataset generator
│   ├── reindex.py                        # folded fields, suggestions, index assertions
│   └── relevance.py                      # NDCG@10 over the golden set
├── fixtures/
│   ├── golden-queries.json               # queries with graded judgments
│   └── skills-vocab.json
├── e2e/                                  # Playwright
└── docs/
```

The boundary that matters: **`api/app/search/` builds pipeline documents and returns them; it does not execute anything.** Every module there is a pure function from typed state to a Mongo document. That is what makes the pipeline snapshot-testable, and it is what lets the panel display exactly what ran — the panel renders the same object the driver received.

## 3. Request flow

### 3.1 A search

```
User applies a filter
      │
      ▼
useSearchState.push()            canonical URL: /search?q=react&t=jobs&exp=senior
      │
      ▼
React Router updates             useSearchParams is the single source of truth
      │
      ▼
useSearchResults(state)          cache key = canonical serialization of the state
      │  cache hit → render immediately (back/forward is free)
      ▼
GET /api/search?...              same short keys as the page URL
      │
      ▼
params.py       Pydantic validates and coerces; unknown values dropped, never raised
filters.py      typed filter documents built from enum domains — no string concatenation
scoring.py      weighted $addFields expression from the active profile
facets.py       one $facet branch per facet, each omitting its own filter
pipeline.py     assembles: $match(text + always-on) → $addFields → $facet
      │
      ▼
Motor executes once              results + total + every facet count in one round trip
      │
      ▼
fallback.py     zero hits? walk the ladder, set meta.strategy
highlight.py    snippets generated and escaped server-side, <mark> only
explain.py      hiw=1? attach the cached explain payload
      │
      ▼
SearchResponse → TanStack Query cache → results, facets, and panel render together
```

One database round trip serves results, total, and every facet count. That is the entire reason for `$facet`, and it is worth the constraints it imposes.

### 3.2 A keystroke

Autocomplete never navigates and never touches history:

```
keypress → composition check → debounce(250ms) → seq++ → abort previous
        → GET /api/suggest → response.seq < lastApplied ? discard : render
```

### 3.3 A result click

`navigator.sendBeacon` posts a `result_click` event with position, and the click increments `click_count` server-side. Fire and forget: navigation never waits on analytics.

## 4. The panel, and why it is not a lie

The "How it works" panel is the product's differentiator, so its accuracy is a correctness requirement, not a nicety.

- **The pipeline it shows is the pipeline that ran.** `pipeline.py` returns a document; the router hands the same object to Motor and to the response. There is no second, prettier description maintained by hand — the class of bug where documentation drifts from behavior is designed out.
- **Index usage comes from `explain("executionStats")`**, parsed for stage type, index name, keys examined, documents examined, and milliseconds. Not from a hardcoded string.
- **Explain is gated and cached.** It runs only when `hiw=1`, cached 60 seconds keyed by the pipeline shape with user values normalized out, so a hundred queries with different terms share one explain. The panel reports its own overhead so nobody mistakes it for query cost.
- **Sanitization:** user input is replaced with `<q>` in the displayed pipeline and shown separately as escaped text; connection strings, database names, and host information never enter the payload.
- **The notes are generated from the pipeline**, not written by hand — if a `$text` stage is present, the note about it being stage-one appears, because that is a property of the object.

## 5. Performance

| Technique | Applies to |
| --- | --- |
| One `$facet` round trip | Results, total, and all facet counts together |
| Selective first stage | `$text` plus always-on filters, because `$facet` branches cannot use indexes |
| Anchored regex on a folded, indexed field | Suggest, the difference between ~6 ms and ~300 ms |
| Field projection per view | Result cards request only the fields they render |
| TanStack Query cache on canonical state | Back and forward render from memory |
| Prefetch on intent | Hovering pagination prefetches that page; hovering a card prefetches the detail |
| Previous data retained | No blank screen between queries — `aria-busy` and a thin progress bar instead |
| Trending cached 5 minutes | An aggregation over the event log never runs per request |
| Explain gated and cached | The panel is never the reason the app is slow |

Budgets are in [PRD §10](./PRD.md#10-success-metrics) and enforced in CI.

## 6. Accessibility

A build gate, not a review item.

- The search box implements the **ARIA 1.2 combobox with listbox popup**: `aria-expanded`, `aria-controls`, `aria-activedescendant`, focus retained in the input, `Escape` closing then clearing.
- Keyboard shortcuts: `/` focuses search, `↑`/`↓` navigate suggestions, `Enter` selects, `?` opens the shortcut sheet. Shortcuts never fire while focus is in a text field other than the search box.
- Facet values are real checkboxes inside a fieldset with a legend — not clickable divs.
- A **polite live region** announces "284 results for react engineer", throttled to at most one announcement per 500 ms so fast typing does not flood the screen reader queue.
- Focus moves to the results heading on a committed search; removing a filter chip moves focus to the next chip or back to the owning facet.
- Both themes meet WCAG AA, including `<mark>` highlight backgrounds — the highlight color is checked against both grounds, since that is the pair most often missed.
- `@axe-core/playwright` runs on every route in three states (trending, results, zero results) and fails CI on any violation.

## 7. Security

Small surface, sharp edges.

| Risk | Mitigation |
| --- | --- |
| NoSQL / regex injection | Filter values are matched against enum domains; `q` reaches Mongo only as a `$text` string or, in the fallback, after `re.escape` with an anchor and a 64-character cap. No user string is ever concatenated into a query document |
| Regex denial of service | Anchored patterns only, escaped input, length caps — no user-supplied quantifiers can exist |
| XSS through highlights | Escaped server-side, `<mark>` the only permitted tag, rendered through a sanitizer allowlist in exactly one audited component |
| Resource exhaustion | `n` is an enum, `p × n` capped at 10,000, filter values capped at 20 per filter, 2-second server-side query timeout, `allowDiskUse` off |
| Request flooding | Per-IP token bucket per endpoint, returning a typed `rate_limited` error with `retry_after_ms` |
| Information disclosure via the panel | Connection strings, database names, and hosts never enter the explain payload; a test asserts this against the serialized response |
| Analytics privacy | No IPs, no user agents, anonymous client-generated session ids rotating daily, 90-day TTL |

## 8. Testing

| Layer | Tool | What it proves |
| --- | --- | --- |
| URL layer (both sides) | Vitest + fast-check, pytest + hypothesis | `parse(serialize(s)) == s`; canonicalization idempotent; garbage coerces to defaults. Run on both implementations against **the same fixture file**, so the TypeScript and Python parsers cannot drift |
| Pipeline builders | pytest snapshots | The generated pipeline document for a given state is exactly as expected — readable diffs when it changes |
| Facet counts | pytest + `testcontainers` | Disjunctive counts match a brute-force reference implementation over random filter states |
| Scoring | pytest | Components sum to the total; tie-breaks deterministic across 100 runs; null-safe on missing fields |
| Fallback ladder | pytest | Each rung triggers on the right condition and reports the right `meta.strategy` |
| Panel accuracy | pytest | The displayed pipeline is identical to the executed one; no credentials in the payload |
| Components | Vitest + Testing Library | Keyboard model, ARIA attributes, announcement content |
| Flows | Playwright | Back/forward correctness, deep-link restore, tab-switch filter dropping, out-of-order suggestion responses under a throttled network |
| A11y | axe-core | Zero violations per route per state |
| Relevance | `scripts/relevance.py` | NDCG@10 on the golden set, failing on regression against the committed baseline |

Integration tests run against a real MongoDB via `testcontainers`, never a mock. A mock would happily accept a pipeline the real server rejects, which defeats the point of testing pipelines.

The **shared URL fixture file** is worth calling out: the same contract is implemented twice, in TypeScript and Python, and a divergence would be invisible until a deep link silently dropped a filter. One fixture, two test suites.

## 9. Decision record

| # | Decision | Instead of | Rationale |
| --- | --- | --- | --- |
| 1 | Pure MongoDB for search | Elasticsearch, Meilisearch, Atlas Search | The constraint is the project. A managed engine answers the interesting questions for us and leaves nothing to show |
| 2 | React SPA (Vite) | Next.js with SSR | No auth, no SEO stake worth an SSR runtime, and the app is a tool rather than a document. Cost: no server-rendered first paint and no crawlable results — accepted, and revisited if the showcase ever needs to rank in search |
| 3 | URL as the only state store | A client store synced to the URL | Two sources of truth is a permanent class of bug; deriving from the URL makes back, forward, and deep links correct by construction |
| 4 | Short URL keys (`q`, `t`, `l`, `exp`) | Verbose descriptive names | A six-filter search still has to be pasteable. The mapping is documented once in SEARCH-SPEC §1 |
| 5 | Single `$facet` round trip | Separate queries for results, count, and each facet | One trip for the whole page. Cost: sub-pipelines cannot use indexes, so the first `$match` must be selective — an acceptable trade at this corpus size, and stated plainly |
| 6 | Dedicated `suggestions` collection | `$text` or regex against the entity collections | Text indexes cannot do prefix matching, and an anchored regex on a folded, indexed field is index-backed. This is the single most transferable detail in the app |
| 7 | Additive score composition | Multiplicative | Components are individually normalized, and an additive breakdown sums to the total — which is what makes the panel's numbers checkable |
| 8 | Reciprocal rank fusion for the global tab | Sorting merged raw scores | `textScore` is not comparable across collections; RRF is rank-based and immune to scale |
| 9 | Pipeline builders as pure functions | Building pipelines inline in route handlers | Snapshot-testable, and it lets the panel display the exact object that executed rather than a hand-maintained description |
| 10 | Ranking profiles in the `config` collection | Constants in code | An experiment becomes a data change, and the A/B toggle becomes a parameter rather than a branch |
| 11 | No query language in v1 | `field:value` parsing, boolean operators | Filters and facets carry v1, and a parser would compete with the panel for attention. Backlogged, not rejected |
| 12 | Synthetic candidate data | A real or scraped dataset | A search demo over real people's profiles carries obligations this project should not take on |

## 10. What could go wrong

| Concern | Signal | Response |
| --- | --- | --- |
| `$facet` too slow as filters get selective-late | Search p95 over 150 ms | Move more filters into stage one where they are index-eligible; cap facet cardinality; last resort, split counts into a second parallel query |
| `$unwind` on skills multiplies documents | Facet timing dominating `db_ms` | Skills capped at 12 per document in the seed; if it still bites, precompute skill counts per filter state in a cache |
| The two URL parsers drift | A deep link drops a filter | The shared fixture file, tested by both suites — the mitigation already exists, it just has to stay in CI |
| The panel drifts from reality | A reviewer spots a pipeline that never ran | Structural: the panel renders the executed object. Guarded by a test asserting identity, not similarity |
| Text search quality disappoints | Zero-result rate over 5% on the golden set | The fallback ladder is the answer, and the caveat is already written in PRD §13. If it becomes the story, `/compare` is the follow-up piece |
| Event collection grows unbounded | Collection size | 90-day TTL index, asserted on startup |
| Explain overhead becomes the latency story | `explain_overhead_ms` rivaling `db_ms` | Already gated and cached; if needed, sample explain rather than running it per query |
