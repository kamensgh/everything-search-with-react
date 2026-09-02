# PRD — Everything Search

**Status:** Draft v1
**Owner:** Kwame Mensah
**Last updated:** 2026-09-02

---

## 1. Summary

Everything Search is a reference implementation of production-grade search UX, built in React. It is a showcase: a single deployed app that demonstrates how real search products work — instant autocomplete, a query language, faceted filtering, URL-driven state, relevance tuning, and the measurement loop around all of it — plus written explanations of the trade-offs behind each choice.

It is not a product with customers. Its users are engineers, designers, and hiring managers who want to see how search is actually built, and its success is measured by whether they leave understanding *why* each pattern exists.

## 2. Problem

Search looks simple and is not. Most tutorials stop at "filter an array on keystroke." Real search products have to answer questions that never appear in those tutorials:

- What happens when the response for keystroke 3 arrives after keystroke 5?
- How does the back button behave after applying four filters and paginating?
- Why do facet counts change when you select a value inside that same facet?
- What does a user see when there are zero results, and how do they recover?
- How does the whole thing work for someone using a screen reader or only a keyboard?
- How do you know a relevance change made things better rather than worse?

There is no single place that shows all of this working together, with the code visible and the reasoning written down. That is the gap this project fills.

## 3. Goals

**G1 — Demonstrate breadth.** Cover the full surface of a search experience: input, suggest, parse, filter, rank, present, measure.

**G2 — Demonstrate depth.** Each area shows the naive version, the failure it produces, and the production fix. The failure modes are the point.

**G3 — Be provably good.** Accessibility, performance, and relevance are verified by automated checks in CI, not asserted in a README.

**G4 — Be reusable.** The search core (query model, URL contract, provider adapters) is framework-agnostic enough to lift into another codebase.

**G5 — Be legible.** Someone can read one page and understand a technique without running the app.

## 4. Non-goals

- Real user accounts, payments, or persistence beyond ephemeral local state.
- A crawler, an ingestion pipeline, or real-time indexing of external sources.
- An admin console for merchandising or synonym management (a read-only view of the config is enough).
- Beating a commercial search engine on relevance. The ranking work exists to demonstrate the loop, not to win a benchmark.
- Mobile-native apps.

## 5. Audience and use cases

| Audience | What they do | What they need |
| --- | --- | --- |
| Engineer evaluating patterns | Lands on a specific technique page, reads it, copies the approach | Isolated, runnable examples with the code beside them |
| Engineer building search now | Lifts the URL-state layer or provider adapter | Clean module boundaries, typed contracts, tests |
| Designer / PM | Explores the demo app, sees state transitions | A realistic app, not a lab; visible empty/error/loading states |
| Hiring manager | Skims in 3 minutes | A landing page that shows the app working and links the depth |

## 6. Product shape

Three surfaces, one codebase.

### 6.1 The App — `/search`

A realistic federated search over a synthetic dataset of ~50,000 documents across five entity types: **People**, **Documents**, **Products**, **Repositories**, **Media**. This is the "everything" in Everything Search — one box that searches across types, with per-type tabs and per-type facets.

The app is the integration test for every technique. If a pattern only works in isolation, it does not count.

### 6.2 The Lab — `/lab/:topic`

Isolated demonstrations, one per technique, each with three panels: the live widget, the failure case (a toggle that reintroduces the naive behavior), and the explanation. Topics map to the capability areas in §7.

### 6.3 The Notes — `/notes/:topic`

Prose write-ups. Each note states the problem, the naive approach, what breaks, the fix, and the cost of the fix. Notes link to both the Lab demo and the source file.

## 7. Capability areas

Each area lists the requirements. `MUST` = required for v1.0, `SHOULD` = desirable, `MAY` = stretch.

### 7.1 Query input and autocomplete

- MUST implement the ARIA 1.2 combobox pattern with a listbox popup: full keyboard navigation (arrows, Home/End, Enter, Escape, Tab), `aria-activedescendant`, and correct focus retention in the input.
- MUST debounce input (default 150ms) and cancel superseded requests with `AbortController`.
- MUST guard against out-of-order responses: a stale response never overwrites a newer one, even if it arrives later.
- MUST handle IME composition — no request fires mid-composition for Japanese, Korean, or Chinese input.
- MUST support a zero-query state: recent searches (local only) and curated popular queries.
- MUST render mixed suggestion kinds in one list: query completions, entity jumps ("go straight to this person"), scope shortcuts ("search Documents for …"), and recent queries — each visually and semantically distinct.
- SHOULD highlight the matched substring in suggestions without breaking on regex-special characters or diacritics.
- SHOULD support inline completion (ghost text) with the remainder selected, dismissible on Backspace.
- MAY support voice input where the browser exposes it.

### 7.2 Query language

- MUST parse a user query into an AST supporting: bare terms, `"quoted phrases"`, `-negation`, `field:value`, `field:"multi word"`, comparison ranges (`price:>50`, `date:2024-01-01..2024-06-30`), `OR` / `AND` (implicit AND), and parentheses.
- MUST be error tolerant. An unbalanced quote or a dangling operator degrades to free text rather than throwing; the user sees a non-blocking hint, never a broken page.
- MUST render recognized operators as inline chips in the input, each removable with a click and with Backspace.
- MUST offer field-name and field-value autocomplete once the user types `field:`.
- SHOULD expose the parsed AST in a debug drawer so the mapping from text to structure is visible.
- SHOULD round-trip: AST → canonical string → AST produces an identical tree.

### 7.3 Filters and facets

- MUST support facet types: single-select, multi-select, hierarchical (nested categories), numeric range, date range, boolean toggle, and rating.
- MUST use disjunctive faceting — counts within a multi-select facet are computed as if that facet's own selection were not applied, so selecting one brand does not zero out the others. The Lab shows the conjunctive version side by side.
- MUST combine facets as OR within a facet and AND across facets, and state this in the UI.
- MUST show applied filters as removable chips above the results, with a "clear all" that also resets pagination.
- MUST keep facet lists stable: selected values pin to the top, ordering does not reshuffle under the cursor as counts update.
- SHOULD support facet search (a filter box inside a facet with many values) and show-more/show-less with a count.
- SHOULD disable rather than hide zero-count values, so the UI does not jump.
- MAY support saved filter sets stored in the URL as a single encoded token.

### 7.4 URL and state contract

- MUST treat the URL as the single source of truth for every piece of search state: query, filters, ranges, sort, page, page size, view mode, and active tab.
- MUST produce canonical URLs — stable parameter order, stable value order within a parameter, defaults omitted — so the same search always yields the same string, and it is safe to cache and compare.
- MUST validate and coerce every parameter through a schema, falling back to defaults on garbage rather than crashing. A hostile URL cannot break the page.
- MUST make browser back and forward exactly reverse the user's steps, including scroll position, with no request storms.
- MUST distinguish push from replace: typing in the box replaces, committing a search or applying a filter pushes.
- MUST render the first page server-side from the URL alone, so a shared link is correct without JavaScript and is indexable.
- SHOULD keep URLs short enough to survive being pasted into chat clients (target < 500 characters for a realistic search).
- SHOULD document the contract as a versioned spec, so old links keep working. See [SEARCH-SPEC.md](./SEARCH-SPEC.md).

### 7.5 Ranking and relevance

- MUST implement BM25 scoring with per-field boosts (title over body), and expose the weights in a tuning panel.
- MUST support typo tolerance with an edit distance scaled to term length, and never apply fuzziness to very short terms.
- MUST support analysis basics: lowercasing, diacritic folding, stop words, stemming, and a synonym list (one-way and equivalent).
- MUST implement deterministic tie-breaking, so equal scores produce a stable order across requests.
- MUST provide a "why this result" panel per result, showing the matched fields, term contributions, and applied boosts.
- SHOULD blend non-textual signals: freshness decay and a popularity prior, each with a visible weight slider.
- SHOULD support pinned results and query-level redirects (the merchandising case).
- MAY implement hybrid retrieval — keyword plus vector similarity, combined with reciprocal rank fusion — as a separate Lab topic with precomputed embeddings.

### 7.6 Results presentation

- MUST keep previous results visible while the next request is in flight, with a subtle pending indicator rather than a blank screen.
- MUST use skeletons matched to the real layout on first load only, so there is no layout shift.
- MUST highlight matched terms in titles and generate context snippets around matches in body text, safely escaped.
- MUST provide a recoverable empty state: did-you-mean spelling correction, the relaxed query it would run, and one-click removal of the filter that most likely caused zero results.
- MUST support all three result-loading modes behind one toggle — numbered pagination, load-more, and infinite scroll — and document the SEO and accessibility trade-off of each.
- MUST announce result counts and state changes to screen readers via a polite live region, throttled so rapid typing does not flood it.
- SHOULD virtualize long result lists while keeping browser find-in-page usable for the visible window.
- SHOULD support grouped federated results ("top 3 per type") and a per-type drill-down.
- MAY support a compact/comfortable density toggle and a grid/list view switch, both URL-persisted.

### 7.7 Performance

- MUST cache by a canonical query signature, dedupe in-flight identical requests, and serve back/forward navigations from cache.
- MUST run the local index in a Web Worker so scoring never blocks typing.
- MUST prefetch the next page on intent (hover or keyboard focus of the pagination control).
- MUST budget: see §9.
- SHOULD stream the results region with Suspense so the shell paints before results resolve.
- SHOULD ship a bundle where the search route's client JavaScript stays under budget, with the parser and index code split out of the initial payload.

### 7.8 Accessibility

- MUST pass automated axe checks on every route in CI with zero violations.
- MUST be fully operable by keyboard alone, including facets, chips, and pagination, with a visible focus ring throughout.
- MUST respect `prefers-reduced-motion` and `prefers-color-scheme`.
- MUST maintain WCAG AA contrast in both themes, including highlight backgrounds.
- SHOULD be verified manually against at least one screen reader, with the walkthrough written up as a note.

### 7.9 Analytics and search quality

- MUST emit a typed event stream: `search_submitted`, `suggest_shown`, `suggest_selected`, `result_clicked` (with position and result id), `no_results`, `filter_applied`, `filter_cleared`, `page_changed`, `query_abandoned`.
- MUST render a local analytics dashboard computing CTR@k, mean reciprocal rank, zero-result rate, and latency percentiles from the session's own events. No third-party analytics, no personal data leaves the browser.
- MUST maintain a golden query set with relevance judgments, and compute NDCG@10 in CI so a ranking change that regresses relevance fails the build.
- SHOULD support an A/B toggle between two ranking profiles with the metric delta shown side by side.

### 7.10 Backend adapters

- MUST define a `SearchProvider` interface covering search, suggest, and facet retrieval, with a normalized response shape.
- MUST ship an in-memory provider as the default, so the demo runs with no external service.
- SHOULD ship at least one real engine adapter (Typesense or Meilisearch) behind an environment flag, with a documented mapping from the internal query IR to that engine's syntax.
- MAY ship a Postgres full-text adapter to show the "you may not need a search engine" path.

## 8. Requirements by release

| Release | Contains |
| --- | --- |
| **v0.1 Walking skeleton** | 7.4 URL contract, in-memory provider, plain results list |
| **v0.5 Core search** | + 7.1 autocomplete, 7.3 facets, 7.6 presentation |
| **v0.8 Depth** | + 7.2 query language, 7.5 ranking, 7.7 performance |
| **v1.0 Showcase** | + 7.8 a11y verified, 7.9 metrics in CI, Lab and Notes complete |
| **Post-1.0** | 7.10 real engine adapter, hybrid retrieval, personalization |

## 9. Success metrics and budgets

These are checked automatically; a regression fails CI.

| Metric | Target |
| --- | --- |
| Keystroke → suggestion rendered (p75, local provider) | < 120 ms |
| Keystroke → suggestion rendered (p95, remote provider) | < 350 ms |
| Search submit → results painted (p75) | < 400 ms |
| INP on the search route | < 200 ms |
| CLS on the search route | < 0.02 |
| Client JS for `/search` (gzipped) | < 180 KB |
| axe violations, all routes | 0 |
| Lighthouse: performance / a11y / best practices / SEO | ≥ 95 each |
| NDCG@10 on the golden set | ≥ baseline, no regression |
| Zero-result rate on the golden set | < 5% |
| Unit + integration line coverage on `packages/search-core` | ≥ 90% |

Qualitative bar: a reader can go from landing page to understanding one technique in under three minutes, and every Lab page states its failure mode explicitly.

## 10. Risks

| Risk | Mitigation |
| --- | --- |
| Scope sprawl — search has infinite depth | Capability areas are fixed in this PRD; new ideas go to a backlog file, not into v1.0 |
| Demo data too clean, so relevance work looks trivial | The generator deliberately injects typos, near-duplicates, sparse fields, and skewed popularity |
| The Lab and the App drift apart | The App imports the same components as the Lab; a lab-only implementation is a review blocker |
| Local index size hurts load time | Index is worker-loaded and chunked; the remote provider path is the fallback if budgets fail |
| "Showcase" becomes an excuse for unfinished work | Every capability has a written definition of done; a partial feature ships behind a flag, not on the main route |

## 11. Open questions

1. Deploy target — Vercel is the path of least resistance for the Next.js runtime; confirm before wiring CI.
2. Does the real-engine adapter ship in the public demo (needs a hosted instance and a cost decision), or stay a local-only path documented with a recorded walkthrough?
3. Dataset theme — the five entity types are generic on purpose. A themed dataset would be more memorable but narrows the "everything" framing.

## 12. Related documents

- [SEARCH-SPEC.md](./SEARCH-SPEC.md) — query grammar, URL parameter contract, facet semantics, response shapes
- [ARCHITECTURE.md](./ARCHITECTURE.md) — stack, module boundaries, data flow, decision record
- [ROADMAP.md](./ROADMAP.md) — milestones, acceptance criteria, sequencing
