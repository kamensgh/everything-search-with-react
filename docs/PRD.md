# PRD — SearchLab

**Status:** Draft v2
**Owner:** Kwame Mensah
**Repository:** `everything-search-with-react`
**Last updated:** 2026-09-02

---

## 1. Summary

SearchLab is a search engineering showcase: a web app that demonstrates how real-world search works end to end — autocomplete, filters, facets, URL state, relevance scoring — over a multi-entity dataset of **Jobs, Companies, and Candidates**.

The differentiator is the **"How it works" panel**. For every query, the app shows the MongoDB pipeline it ran, which indexes were hit, the scoring breakdown for the top result, and the latency. Most search demos show you the results. This one shows you the machine.

The search layer is pure MongoDB — no Elasticsearch, no Meilisearch, no Atlas Search. That is a deliberate constraint: it keeps the "I built this" story clean, and it forces the interesting engineering into the aggregation pipeline where it can be shown.

## 2. Problem

Search looks simple and is not. Tutorials stop at "filter an array on keystroke," and the questions that actually decide whether a search feature is good never come up:

- What happens when the response for keystroke 3 arrives after keystroke 5?
- How does the back button behave after applying four filters and paginating?
- Why do facet counts collapse to zero the moment you select one value inside a multi-select facet?
- What does a user see when there are zero results, and how do they get out of it?
- Which index did that query actually use, and how would you know?

Nowhere shows all of this working together with the mechanism visible. That is the gap.

## 3. Goals

**G1 — Show the mechanism.** Every query exposes its pipeline, indexes, score breakdown, and latency. This is the feature that turns a competent search demo into a showcase.

**G2 — Cover the real surface.** Multi-entity search, typeahead, facets, URL state, relevance, trending, zero-result recovery, highlighting — all of it working together, not as isolated demos.

**G3 — Be honest about the constraint.** Pure Mongo will not match a dedicated engine on typo tolerance. The docs say so, show where it hurts, and show the mitigation.

**G4 — Be provably good.** Accessibility, latency, and relevance are checked automatically, not asserted.

**G5 — Read like a case study.** The README and the panel together should let a senior engineer understand the design in ten minutes without cloning anything.

## 4. Non-goals

- Authentication, user accounts, applications, or messaging. This is a public read-only showcase.
- Real-time indexing. Seed once, reindex on demand.
- Multi-language search. English only for v1.
- A general-purpose query language (`field:value`, boolean operators, grouping). Filters and facets carry v1; see the backlog in §11.
- Beating a dedicated search engine on relevance quality.
- Native mobile apps. Desktop-first, responsive down to tablet and phone.

## 5. Target users

| Audience | What they do | What they need from it |
| --- | --- | --- |
| Recruiter or senior engineer evaluating the author | Skims for three minutes, opens the panel once | The app working above the fold; depth reachable in one click |
| Developer learning how search works | Runs a query, reads the pipeline, changes a filter, reads it again | The panel to be accurate and legible, and the code to match it |
| The author, as a reference implementation | Lifts the pipeline builder or URL layer into another project | Clean module boundaries and typed contracts |

## 6. Product overview

A single search interface over three entity types, with a fourth "Global" tab that ranks across all of them.

**Layout.** Split view, desktop-first: search box and results on the left, the collapsible "How it works" panel on the right. Developer-tool aesthetic — Linear meets the Algolia demo. Monospace for query, pipeline, and index display. Dark mode by default with a light toggle.

**Keyboard.** `/` focuses the search box, `↑`/`↓` move through suggestions, `Enter` selects, `Escape` closes the dropdown then clears, `?` opens the shortcut sheet.

## 7. Core features

Requirements are marked `MUST` (v1.0), `SHOULD` (desirable), `MAY` (stretch).

### 7.1 Multi-entity search

- MUST search three collections: **Jobs**, **Companies**, **Candidates**, with a tab per entity plus a **Global** tab.
- MUST give each entity its own result card layout, its own filter set, and its own facets.
- MUST rank the Global tab across all three collections. Raw scores from different collections are not comparable, so Global merges per-entity ranked lists with reciprocal rank fusion rather than sorting on raw score. See [SEARCH-SPEC §5](./SEARCH-SPEC.md#5-relevance-scoring).
- MUST show per-tab result counts in the tab bar, so switching tabs is an informed choice.
- MUST preserve the query when switching tabs, drop filters that do not apply to the new entity, and say so — a toast naming how many filters were cleared, never a silent drop.

### 7.2 Autocomplete / typeahead

- MUST debounce client input at 250 ms (tunable 200–300 ms, exposed in the panel).
- MUST serve suggestions from a dedicated `suggestions` collection using an **anchored, case-sensitive regex on a pre-folded lowercase field**, so the query uses an index. A case-insensitive regex would defeat the index; this detail is called out in the panel because it is the whole reason the endpoint is fast.
- MUST cancel superseded requests with `AbortController` **and** discard out-of-order responses with a monotonic sequence guard. Cancellation reduces waste; only the sequence guard guarantees correctness.
- MUST show recent searches (local, clearable) and trending suggestions when the input is empty.
- MUST implement the ARIA combobox keyboard model, with `aria-activedescendant` and focus retained in the input.
- MUST not fire requests mid-IME-composition.
- MUST highlight the matched prefix in each suggestion, with the user's input regex-escaped before matching.
- SHOULD mix suggestion kinds in one list — query completions, entity jumps ("go to this company"), and skill terms — each visually distinct and capped per kind.
- MAY offer inline ghost-text completion.

### 7.3 Filters and facets

- MUST sync every filter to the URL in both directions.
- MUST support these filter sets:
  - **Jobs** — role, location, salary range, remote/onsite/hybrid, experience level, skills
  - **Companies** — industry, size, HQ location, funding stage
  - **Candidates** — skills, years of experience, location, availability
- MUST compute facet counts server-side in a single `$facet` aggregation, alongside results and total, so one round trip serves the whole page.
- MUST use **disjunctive counting** for multi-select facets: a facet's own counts are computed with that facet's filter excluded. Without this, selecting one skill zeroes every other skill and multi-select is multi-select in name only.
- MUST combine as OR within a facet, AND across facets, and state this in the interface.
- MUST show zero-count values as disabled rather than hiding them, and keep selected values pinned to the top so the list does not reshuffle under the cursor.
- MUST show applied filters as removable chips with a clear-all that also resets pagination.
- SHOULD offer an in-facet search box for facets with many values (skills, locations), and show-more past the first 8.

### 7.4 Relevance scoring

- MUST compute a custom weighted score in the aggregation pipeline, combining: title or name match (highest weight), tag or skill match, description match, recency boost, and popularity boost from click count.
- MUST make the weights configuration, not code, so a profile change is data.
- MUST expose the per-component breakdown for the top result in the panel, with the components reconciling to the displayed total.
- MUST break ties deterministically, ending on `_id`, so pagination does not shuffle equal-scored documents between requests.
- SHOULD offer an A/B toggle between two weight profiles with the ranking difference visible.

### 7.5 URL as the source of truth

- MUST represent every piece of search state in the URL: query, tab, all filters, sort, page, and panel visibility.
- MUST use short parameter keys (`q`, `t`, `l`, `exp`, `p`) so a filtered URL stays pasteable.
- MUST canonicalize — defaults omitted, fixed parameter order, values sorted within a filter — so the same search always produces the same string and is safe to cache and compare.
- MUST validate and coerce every parameter, falling back to defaults on garbage. A hostile URL cannot break the page or reach the database as a string.
- MUST make back and forward exactly reverse the user's steps: typing replaces, committing and filtering push.
- MUST make deep links work — a shared URL reproduces the exact state, including the open panel.

### 7.6 Empty query means trending

- MUST show trending queries and popular results when the query is empty, rather than an empty state.
- MUST derive trending from the `search_events` collection over a rolling 7-day window, excluding zero-result queries and queries under 2 characters.
- MUST cache the trending computation (5-minute TTL); it is not recomputed per request.
- SHOULD show popular results per entity type, derived from click counts.

### 7.7 Zero-result handling

- MUST run a documented fallback ladder rather than a bare empty state: text search → relaxed matching via escaped prefix regex → did-you-mean from the suggestions dictionary.
- MUST offer one-click removal of the filter most likely responsible, identified by which single filter's removal recovers the most results.
- MUST keep showing all facets with zero counts rather than hiding them — a filter panel that disappears strands the user.
- MUST record every zero-result query as an event; it is the highest-value analytics signal in the app.

### 7.8 Highlighting

- MUST highlight matched terms in titles, names, and description snippets.
- MUST generate snippets around the match rather than truncating from the start of the field.
- MUST escape content server-side and permit `<mark>` only, rendered through a sanitizer allowlist on the client. Highlighting user input is the most common XSS hole in search UIs.

### 7.9 "How it works" panel

The differentiator. It must be accurate, or it is worse than not having it.

- MUST show, for the current query: the MongoDB aggregation pipeline as executed (user input substituted by a placeholder token, rendered as text), which indexes were used with keys and documents examined, the scoring breakdown for the top result, and latency split into database time and serialization time.
- MUST source index usage from a real `explain("executionStats")` run, not from a hardcoded description.
- MUST run explain only when the panel is open, and cache it per pipeline shape for 60 seconds — the panel must not be the reason the app is slow.
- MUST annotate the pipeline with the constraints that shaped it, for example that `$text` must be the first stage and that `$facet` sub-pipelines cannot use indexes.
- MUST never expose connection strings, database names, or host information.
- SHOULD link each pipeline stage to the source function that built it.

### 7.10 Analytics dashboard

- MUST record a typed event stream: `search`, `suggest_shown`, `suggest_click`, `result_click` (with position), `zero_result`, `filter_apply`, `tab_switch`.
- MUST render a light dashboard: popular queries, zero-result queries, average and p95 latency, and click-through rate by position.
- MUST NOT collect personal data. Anonymous client-generated session ids, no IP storage, and a 90-day TTL index on the events collection.
- SHOULD compute click-through rate at position, since it is the metric that shows whether ranking is working.

## 8. User flow

1. Land on `/search` → trending queries and popular results across all entities.
2. Type → debounced typeahead dropdown, keyboard navigable.
3. Submit → URL becomes `/search?q=react&t=jobs&l=remote&exp=mid`.
4. Apply filters → URL updates, facet counts refresh, results re-rank, page resets to 1.
5. Toggle the panel → pipeline, indexes, scoring, latency.
6. Click a result → popularity counter increments via a fire-and-forget beacon, detail view opens.
7. Share the URL → the recipient sees exactly the same state.

## 9. Edge cases

| Case | Handling |
| --- | --- |
| Empty query | Trending queries and popular results, not an empty box |
| Zero results | Fallback ladder, did-you-mean, and one-click removal of the most restrictive filter |
| Filter combination yields zero | Facets stay visible with zero counts; filters are never hidden |
| Long URLs | Short parameter keys, values sorted and deduplicated, defaults omitted |
| Autocomplete race | `AbortController` plus a monotonic sequence guard on responses |
| Spam typing | Client debounce plus a server-side per-IP token bucket returning a typed `rate_limited` error the UI renders in place |
| Regex injection | User input escaped before regex construction, anchored, and length-capped |
| Case and accent sensitivity | Lowercase and diacritic folding applied identically at index time and query time |
| Mongo text index limits | One text index per collection, no prefix matching, no typo tolerance — worked around by the suggestions collection and the fallback ladder, and stated in the panel |
| Explain overhead | Explain runs only with the panel open, cached per pipeline shape |

## 10. Success metrics

Checked automatically; a regression fails CI.

| Metric | Target |
| --- | --- |
| Suggest endpoint, server time (p95) | < 40 ms |
| Keystroke → suggestion rendered (p95) | < 350 ms |
| Search endpoint, server time (p95) | < 150 ms |
| Submit → results painted (p75) | < 500 ms |
| Interaction to next paint | < 200 ms |
| Cumulative layout shift on `/search` | < 0.02 |
| axe violations, every route and state | 0 |
| Lighthouse, all four categories | ≥ 95 |
| NDCG@10 on the golden query set | no regression against the committed baseline |
| Zero-result rate on the golden set | < 5% |
| Coverage on pipeline builders and URL layer | ≥ 90% |
| Documents seeded | ~5,000 jobs · ~1,000 companies · ~2,000 candidates |

Qualitative bar: an engineer can open the panel on any query and correctly describe what the database did.

## 11. Backlog — after v1

Ordered by likely value. None of these are v1 scope.

1. **`/compare` route** — the same query run against Mongo text search, Atlas Search, and Meilisearch side by side, with latency and result-set diff. The strongest follow-up piece, and the natural sequel to the panel.
2. **Query language** — `field:value`, ranges, negation, phrases, parsed to an AST with error recovery. Interesting, but filters and facets already carry v1, and this would compete with the panel for attention.
3. **Typo tolerance** — trigram index or a Levenshtein pass over the suggestions dictionary, closing the gap with dedicated engines.
4. **Saved searches** — the URL is already the state, so a saved search is a stored string.
5. **Multi-language analysis** — per-language stemming, including a case where whitespace tokenization fails outright.

## 12. Assumptions

- No authentication; the app is public and read-only.
- English only.
- No real-time indexing; seeding is a script, reindexing is a command.
- Pure MongoDB for the search layer. Atlas is acceptable as a hosting choice; Atlas **Search** is not used, because it would answer the interesting questions for us.
- Single-region deployment. Latency numbers are stated for that region.

## 13. Honest caveats

- **Pure Mongo will lose to Elastic and Meilisearch on typo tolerance.** `$text` has no fuzzy matching. The mitigations — a suggestions dictionary, a regex fallback ladder, did-you-mean — are real but partial. The panel is what elevates this from "basic search" to a showcase, which is why §7.9 is not optional.
- **`$facet` sub-pipelines do not use indexes.** Every branch scans the documents that survive the first `$match`, so that first stage has to be selective. At this dataset size it is comfortable; at 10 million documents it would not be, and the docs say so.
- **Global-tab relevance across collections is genuinely hard.** Reciprocal rank fusion is a defensible answer, not a perfect one.
- **The panel adds a query when open.** Explain is not free; it is gated and cached, and the panel itself reports its own overhead.

## 14. Open questions

1. Deployment split — static frontend plus a FastAPI service and Mongo Atlas free tier is the cheapest path. Confirm before wiring CI.
2. Does the seeded dataset stay generic fake data, or draw from a public jobs dataset for realism? Generic keeps licensing simple and lets pathologies be injected deliberately.
3. Should the panel be open by default on first visit? Open shows the differentiator immediately; closed shows a cleaner product. Current lean: open on first visit, remembered thereafter.

## 15. Related documents

- [SEARCH-SPEC.md](./SEARCH-SPEC.md) — URL contract, API contracts, facet semantics, scoring, event schema
- [DATA-MODEL.md](./DATA-MODEL.md) — collections, schemas, index plan, seeding
- [ARCHITECTURE.md](./ARCHITECTURE.md) — stack, layout, pipeline construction, testing, security, decision record
- [ROADMAP.md](./ROADMAP.md) — the seven phases with acceptance criteria
