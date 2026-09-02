# Architecture

**Status:** Draft v1
**Companion documents:** [PRD.md](./PRD.md) · [SEARCH-SPEC.md](./SEARCH-SPEC.md) · [ROADMAP.md](./ROADMAP.md)

---

## 1. Stack

| Concern | Choice | Why this one |
| --- | --- | --- |
| Framework | **Next.js 15, App Router** | Search state lives in the URL, and search results want to be server-rendered and indexable. RSC lets the first page of results render on the server with no client fetch, while the interactive parts stay client components. A plain SPA would make §7.4 of the PRD (SSR from the URL alone) impossible. |
| Language | **TypeScript, strict** | The three contracts in the spec are types. `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` on. |
| Styling | **Tailwind CSS + CSS variables for theming** | Fast, and the token layer keeps light/dark and contrast requirements in one place. |
| Components | **Radix UI primitives**, custom-composed | The combobox, popover, and slider need correct ARIA and focus management. Hand-rolling those is how a11y goals get missed; Radix gives the behavior and leaves the markup and styling open. |
| Server state | **TanStack Query** | Request dedupe, `keepPreviousData` for the no-blank-screen requirement, cache keyed by the canonical query signature, and prefetch on intent. |
| URL state | **`nuqs`, wrapped in a project-local layer** | Typed search params synchronized with the App Router. The wrapper owns canonicalization and push/replace semantics so components never touch the router directly. |
| Validation | **Zod** | One schema drives URL parsing, API input validation, and the generated TypeScript types. |
| Local index | **Orama**, in a Web Worker | Supports BM25, typo tolerance, facets, and stemming in the browser, so the demo runs with zero infrastructure. |
| Testing | **Vitest** (unit), **Testing Library** (component), **Playwright** (e2e + a11y), **axe-core** | The parser and URL layer are pure functions — cheap, exhaustive unit tests. Behavior like back/forward and focus order can only be proven in a real browser. |
| Charts (analytics page) | **Recharts** | Small surface, and the dashboard needs four chart types, not a visualization framework. |
| CI | **GitHub Actions** | Typecheck, lint, unit, e2e, axe, Lighthouse CI, and the NDCG relevance gate. |
| Deploy | **Vercel** | Matches the Next.js runtime; preview deployments per PR make the Lab reviewable. |

**Deliberately not used:** a state management library (the URL and TanStack Query cover all of it), a component kit with opinionated styling (the point is to show the primitives), a hosted search service on the critical path (the demo must run offline).

## 2. Repository layout

A pnpm workspace, so the reusable search core is physically separated from the demo app and can be lifted out.

```
everything-search-with-react/
├── apps/
│   └── web/                          # Next.js app
│       ├── app/
│       │   ├── (marketing)/page.tsx          # landing
│       │   ├── search/
│       │   │   ├── page.tsx                  # RSC: parse URL → provider → first paint
│       │   │   ├── search-client.tsx         # interactive shell
│       │   │   └── loading.tsx               # streamed skeleton
│       │   ├── lab/[topic]/page.tsx          # isolated demos
│       │   ├── notes/[slug]/page.tsx         # MDX write-ups
│       │   ├── analytics/page.tsx            # session metrics dashboard
│       │   └── api/
│       │       ├── search/route.ts
│       │       ├── suggest/route.ts
│       │       └── entity/[type]/[id]/route.ts
│       ├── components/
│       │   ├── search-box/       # input, combobox, chips, inline completion
│       │   ├── facets/           # one component per facet kind
│       │   ├── results/          # list, card, snippet, highlight, empty, error
│       │   ├── pagination/       # pages | load-more | infinite
│       │   └── debug/            # explain panel, AST viewer, timing strip
│       └── hooks/
│           ├── use-search-state.ts     # URL ⇄ state, the only router consumer
│           ├── use-search-results.ts   # TanStack Query wrapper
│           └── use-suggestions.ts      # debounce, abort, sequence guard
├── packages/
│   ├── search-core/              # framework-agnostic, zero React
│   │   ├── src/query/            # tokenizer, parser, AST, compiler → IR
│   │   ├── src/url/              # serialize, parse, canonicalize, migrate
│   │   ├── src/ranking/          # BM25, profiles, scoring, explain
│   │   ├── src/facets/           # bitsets, disjunctive counting
│   │   └── src/types/            # the contracts from SEARCH-SPEC
│   ├── search-providers/
│   │   ├── memory/               # Orama-backed, default
│   │   ├── typesense/            # optional, env-flagged
│   │   └── postgres/             # optional, tsvector + pg_trgm
│   └── fixtures/                 # dataset generator, golden queries, judgments
├── e2e/                          # Playwright specs
└── docs/                         # this folder
```

The boundary that matters: **`packages/search-core` imports nothing from React, Next, or any provider.** It is pure functions over the types in the spec. Everything that is hard to get right — parsing, canonicalization, scoring, facet math — lives there and is tested without a DOM.

## 3. Data flow

### 3.1 A search request, end to end

```
User types "keyboard brand:acme" and hits Enter
        │
        ▼
useSearchState.commit()                    ← push to history, canonical URL
        │
        ▼
Next.js navigates → /search?q=keyboard+brand%3Aacme
        │
        ├──▶ Server (RSC)                          ├──▶ Client
        │    parseSearchState(searchParams)        │    useSearchResults(state)
        │    → Zod validate & coerce               │    → cache key = hash(IR)
        │    → parseQuery(q) → AST                 │    → hit? render from cache
        │    → compile(AST, filters) → IR          │    → miss? GET /api/search
        │    → provider.search(IR)                 │
        │    → stream results into the shell       │
        ▼                                          ▼
   SearchResponse ─────────────── hydrate ─────────┘
        │
        ▼
   Results + facets + diagnostics + timing
```

The client never re-fetches what the server already rendered: the RSC result seeds the TanStack Query cache under the same key the client would compute, so hydration is a cache hit.

### 3.2 Autocomplete, which is a different problem

Autocomplete does not navigate and does not touch history. It runs on its own path with its own guarantees:

```
keypress → composition check → debounce(150ms) → seq++ → abort previous
        → GET /api/suggest → response.seq < lastApplied ? discard : render
```

Three failure modes this closes, all demonstrated in the Lab with the guard removable:

1. **Flicker** — an old response overwrites a newer one (fixed by the sequence guard).
2. **Wasted work** — every keystroke fires a request (fixed by debounce plus abort).
3. **Broken IME** — a request fires mid-composition and suggests on a partial glyph (fixed by `compositionstart`/`compositionend` gating).

### 3.3 Provider interface

The single seam between the app and any engine:

```ts
interface SearchProvider {
  readonly id: string;
  readonly capabilities: {
    typoTolerance: boolean;
    disjunctiveFacets: boolean;
    highlighting: boolean;
    vectorSearch: boolean;
  };
  search(query: SearchQuery, signal?: AbortSignal): Promise<SearchResponse>;
  suggest(prefix: string, opts: SuggestOptions, signal?: AbortSignal): Promise<Suggestion[]>;
  get(type: EntityType, id: string): Promise<Hit | null>;
}
```

The UI reads `capabilities` and degrades visibly rather than silently — if a provider cannot do disjunctive facets, the facet panel says so, which is more honest and more educational than hiding it.

Adapters map the IR to engine syntax. That mapping is the interesting artifact, and each adapter's README documents it as a table: IR clause → engine expression, plus what the engine cannot express.

### 3.4 Rendering strategy

| Region | Rendering | Reason |
| --- | --- | --- |
| Page shell, facet labels, static chrome | Server component | No interactivity, no JS cost |
| First page of results | Server component, streamed via Suspense | Shareable links work without JS; good for SEO and first paint |
| Search box, facet controls, pagination | Client components | They own interaction state |
| Subsequent pages, filter changes | Client fetch to `/api/search` | Avoids a full RSC round trip per keystroke-scale interaction |
| Local index search (Lab, offline mode) | Web Worker | Scoring must never block typing — this is the INP budget |

## 4. Performance plan

The budgets are in the PRD §9. How they are met:

- **Typing stays at 60fps.** No scoring on the main thread. The local index lives in a worker behind a Comlink-style message API; the parser runs on the main thread but is O(query length) and measured in microseconds.
- **No blank screens.** `keepPreviousData` holds the old results while the new request runs, with `aria-busy` and a thin progress bar. Skeletons are for the first load only.
- **Cache aggressively, key precisely.** The cache key is a stable hash of the IR, not the URL string, so `utm_*` parameters and parameter reordering do not fragment the cache.
- **Prefetch on intent.** Hovering or focusing a pagination control prefetches that page; hovering a result prefetches its entity.
- **Split the heavy code.** The query parser, the analytics dashboard, and the local index all load on demand. The `/search` route's initial client bundle carries the search box, facets, and results only.
- **Ship less data.** API responses return only the fields the current view renders; the grid view and the list view request different field sets.
- **Measure in CI.** Lighthouse CI on every PR against the budgets, plus a Playwright trace that asserts the p75 keystroke-to-suggestion timing on a fixed dataset.

## 5. Accessibility plan

Treated as a build gate, not a review item.

- The search box implements the **ARIA 1.2 combobox with listbox popup** pattern via Radix, verified against the APG behavior checklist: `role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant` (focus stays in the input), Escape closes then clears, Home/End move within the input.
- A **polite live region** announces "N results for X", throttled to at most one announcement per 500ms so fast typing does not flood the screen reader queue.
- **Focus management:** committing a search moves focus to the results heading; removing a filter chip moves focus to the next chip or back to the facet that owned it; opening a facet's "show all" dialog traps focus and restores it on close.
- **Every control is a real control.** Facet values are checkboxes in a fieldset with a legend, not clickable divs.
- **Automated:** `@axe-core/playwright` on every route and in three states each (empty, results, zero-results), failing CI on any violation.
- **Manual:** one VoiceOver and one NVDA pass per milestone, written up as a note with what needed fixing — that write-up is itself a showcase artifact.

## 6. Testing strategy

| Layer | Tool | What it proves |
| --- | --- | --- |
| Query parser | Vitest + fast-check | Round-trip property: `stringify(parse(s))` reparses to the same AST; no input throws; fuzzed input never exceeds clause limits |
| URL layer | Vitest + fast-check | `parse(serialize(state)) === state`; canonicalization is idempotent; malformed params coerce to defaults |
| Ranking | Vitest | Known corpus, asserted orderings; explain output sums to the final score; tie-break determinism across 100 runs |
| Facets | Vitest | Disjunctive counts match a brute-force reference implementation on random states |
| Components | Testing Library | Keyboard interaction, ARIA attributes, announcement content |
| Flows | Playwright | Back/forward correctness, deep-link restore, SSR-without-JS, race-condition scenario with a throttled network |
| A11y | axe-core | Zero violations per route per state |
| Performance | Lighthouse CI + Playwright traces | Budgets in PRD §9 |
| Relevance | Custom runner | NDCG@10 on the golden set, fails on regression against the committed baseline |

The relevance gate is the unusual one and the most valuable to show: `fixtures/golden-queries.json` holds queries with graded judgments (0–3 per document), CI scores the current ranking profile, and a PR that drops NDCG@10 fails with a per-query diff of what moved. Ranking changes stop being vibes.

## 7. Security

The attack surface of a search UI is small but sharp.

- **Reflected XSS via highlights** is the primary risk. Highlights are generated server-side from indexed content, escaped there, and restricted to `<mark>`; the client renders through a sanitizer allowlist. No `dangerouslySetInnerHTML` outside that one audited component.
- **Query injection** is structurally impossible: adapters build engine queries from the typed IR, never by concatenating user strings.
- **Resource exhaustion:** clause count capped at 32, query length at 512, `size` limited to an enum, `page × size` capped at 10,000, and provider calls run under a 2s timeout with an abort.
- **Rate limiting** on `/api/search` and `/api/suggest` per IP, returning a typed `rate_limited` error that the UI renders in place.
- **No PII.** Analytics events stay in the browser; recent searches live in `localStorage` and are clearable from the UI.

## 8. Decision record

| # | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| 1 | Next.js App Router | Vite SPA, Remix, TanStack Start | SSR from the URL is a hard requirement (PRD §7.4); RSC keeps the results server-rendered while the controls stay interactive |
| 2 | URL is the only source of truth for search state | Redux/Zustand store with URL sync | A store plus a URL is two sources of truth and a permanent bug source; deriving state from the URL makes back/forward correct by construction |
| 3 | Hand-written recursive-descent parser | PEG.js, Lezer, a regex pipeline | Error tolerance and precise diagnostic spans need control a generated parser makes awkward; the parser is also a showcase artifact worth reading |
| 4 | Orama for the local index | MiniSearch, FlexSearch, Lunr | BM25 plus native facet and typo support; MiniSearch would need facets hand-built, Lunr is unmaintained for this purpose |
| 5 | Provider adapter interface from day one | Wire the in-memory engine directly, refactor later | The interface is the point of the project; retrofitting a seam after the UI has grown around one engine never happens cleanly |
| 6 | TanStack Query for server state | `useEffect` + `fetch`, SWR, RSC-only | Dedupe, previous-data retention, and prefetching are all required behaviors and all subtle to hand-roll |
| 7 | pnpm workspace with a separate `search-core` | Single app, `src/lib/search` | Enforces the no-React boundary mechanically; makes "lift this into your project" real rather than aspirational |
| 8 | Multiplicative score composition | Weighted additive sum | Signals on different scales compose without one swamping the others, and the explain panel reads naturally as a product of factors |
| 9 | Web Worker for local search | Main-thread with time slicing | INP < 200ms while typing is not achievable with scoring on the main thread past a few thousand documents |
| 10 | Synthetic dataset, generated and committed as a seed | A real dataset (Wikipedia dump, product feed) | Reproducibility, no licensing questions, and the ability to inject specific pathologies (typos, near-duplicates, sparse fields) that make relevance work visible |

## 9. What could go wrong

| Concern | Signal to watch | Response |
| --- | --- | --- |
| Local index too large for the bundle budget | `/search` bundle over 180 KB, or worker init over 300ms | Chunk the index by entity type, load on tab activation; fall back to the API path |
| Disjunctive faceting too slow in the memory provider | Facet timing over 50ms at 50k docs | Precompute per-value bitsets at index time; cache the filter bitsets per request |
| RSC/client boundary confusion slows development | Repeated "cannot use hooks in server component" churn | Keep one client shell per route, pass server-fetched data down as props; the boundary is a documented rule, not a per-file decision |
| The Lab pages become stale forks of the App | A Lab demo diverges from the App's behavior | Lab pages import App components; a Lab-only reimplementation fails review |
| Relevance gate becomes noise | Flaky NDCG failures on unrelated PRs | Fixed seed, fixed corpus, tolerance band of ±0.005, and the baseline is committed and updated deliberately |
