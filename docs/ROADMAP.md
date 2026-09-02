# Roadmap

**Status:** Draft v1
**Companion documents:** [PRD.md](./PRD.md) · [SEARCH-SPEC.md](./SEARCH-SPEC.md) · [ARCHITECTURE.md](./ARCHITECTURE.md)

Nine milestones. Each is independently demoable and ends with a working deploy — no milestone is "plumbing that pays off later." Estimates assume one developer working part-time; treat them as sequencing, not commitments.

---

## M0 — Foundations

**Goal:** an empty but correct skeleton, with the quality gates in place before there is anything to gate.

- pnpm workspace, `apps/web` (Next.js 15, TS strict), `packages/search-core`, `packages/fixtures`
- ESLint + Prettier + `tsc --noEmit`, all wired into a pre-push hook
- Vitest configured for `search-core`, Playwright configured with a smoke test
- GitHub Actions: typecheck → lint → unit → build → e2e, on every PR
- Vercel project with preview deployments
- Tailwind with the theme token layer; light and dark shells, `prefers-color-scheme` respected
- Dataset generator: 50k documents across 5 entity types, seeded and deterministic, with injected pathologies (10% typo'd titles, near-duplicate clusters, 15% missing optional fields, Zipf-distributed popularity)

**Done when:** `pnpm dev` serves a themed empty shell, CI is green on a PR, and `pnpm gen:data` reproduces byte-identical fixtures from a fixed seed.

---

## M1 — Walking skeleton: URL → results

**Goal:** the load-bearing contract, end to end, with no polish.

- `search-core/url`: `parseSearchState`, `serializeSearchState`, canonicalization, Zod schemas, coercion of invalid input
- `search-core/types`: the contracts from the spec
- Memory provider over Orama: `search()` returning hits, total, and timing
- `/search` as a server component: parse URL → provider → render an unstyled list
- `use-search-state` hook: the only module in the app that touches the router
- Property tests for the round-trip and idempotence rules

**Done when:** a URL like `/search?q=keyboard&page=2&sort=date_desc` renders the correct results server-side with JavaScript disabled, and 200 randomly generated states survive `parse(serialize(s)) === s`.

---

## M2 — Facets

**Goal:** filtering that behaves the way users expect, including the part most implementations get wrong.

- All six facet kinds: single, multi, hierarchy, range, toggle, rating
- Disjunctive faceting in the memory provider via per-value bitsets, with a brute-force reference implementation in tests
- Facet URL serialization (`f=`, `r=`), applied-filter chips, clear-all
- Display rules from the spec: pinned selections, deterministic ordering, disabled zero-counts, show-more, in-facet search
- Facet-state changes reset `page` to 1 and push history

**Done when:** selecting a second value in a multi-select facet is possible (the disjunctive test), counts match the brute-force reference on 500 random states, and every facet is operable by keyboard alone.

---

## M3 — Autocomplete

**Goal:** the highest-visibility surface, done correctly rather than plausibly.

- ARIA 1.2 combobox via Radix: keyboard model, `aria-activedescendant`, Escape semantics
- `use-suggestions`: debounce, `AbortController`, sequence-number guard, IME composition gating, 2-character minimum
- Mixed suggestion kinds — completions, entities, scopes, recents — with per-kind caps and ordering
- Zero-query state: recent searches from `localStorage` (clearable) plus curated popular queries
- Safe substring highlighting (regex-escaped, diacritic-aware)
- `/api/suggest` route with its own cache policy

**Done when:** a Playwright test that throttles the network to force out-of-order responses proves no stale suggestion is ever rendered, and the whole flow — type, arrow down, Enter — works with the mouse untouched.

---

## M4 — Query language

**Goal:** power-user syntax that never punishes ordinary users.

- Tokenizer and recursive-descent parser producing the AST in the spec
- Error recovery for every case in the spec's tolerance table, each producing a `ParseDiagnostic` with a span
- Compiler: AST + URL filters → `SearchQuery` IR
- Field registry with aliases and value providers; `field:` autocomplete for names and values
- Inline chip rendering in the input, removable by click and by Backspace
- AST debug drawer behind `debug=1`

**Done when:** every example in the spec's §2.2 table parses to the documented tree, fuzzed input never throws and never exceeds the clause cap, and the canonical-string round-trip property holds.

---

## M5 — Ranking and relevance

**Goal:** make relevance visible, tunable, and provable.

- BM25 with per-field boosts; analysis chain (lowercase, fold diacritics, stop words, stemming, synonyms)
- Typo tolerance with length-scaled edit distance
- Ranking profiles as data; freshness decay and popularity prior, both weighted
- Deterministic tie-breakers ending in `id`
- "Why this result" explain panel, with factors summing to the displayed score
- Golden query set with graded judgments; NDCG@10 runner
- CI relevance gate with a committed baseline and a per-query diff on failure

**Done when:** switching profiles visibly reorders results, the explain panel reconciles with the score to within floating-point tolerance, and a deliberately bad weight change fails CI with a readable diff.

---

## M6 — Results and states

**Goal:** everything around the results list — which is where most of the perceived quality lives.

- Highlighted titles, generated snippets, sanitized rendering
- Loading behavior: skeletons on first load, previous-data retention with a pending indicator afterward
- Recoverable empty state: did-you-mean, relaxed query, one-click removal of the most restrictive filter
- All three loading modes behind the `mode` parameter, each with its documented trade-off in the UI
- Typed error states rendered in place; partial results on provider timeout
- Live-region announcements, throttled
- Grouped federated view ("top 3 per type") and per-type tabs
- Result virtualization for long lists

**Done when:** the zero-result state offers a working recovery path for every golden query designed to produce zero results, and switching pagination modes preserves position and history semantics.

---

## M7 — Performance and accessibility

**Goal:** turn the PRD's numbers into build gates.

- Move the local index into a Web Worker; measure INP before and after and keep both numbers
- Cache keyed by IR hash; in-flight dedupe; prefetch on hover and focus
- Code-split the parser, the analytics dashboard, and the index
- Field projection per view mode
- Lighthouse CI with the PRD budgets; Playwright timing assertions for keystroke-to-suggestion
- `@axe-core/playwright` across every route in empty, results, and zero-result states
- Manual VoiceOver and NVDA passes, written up as notes

**Done when:** every budget in PRD §9 passes in CI on a cold preview deployment, and the axe suite reports zero violations.

---

## M8 — Analytics, Lab, and Notes

**Goal:** the showcase layer — the part that makes the work legible to someone who will not read the source.

- Typed event stream and the local analytics dashboard: CTR@k, MRR, zero-result rate, latency percentiles
- A/B toggle between two ranking profiles with a live metric delta
- Lab pages, one per technique, each with the live widget, a toggle that reintroduces the naive behavior, and the explanation
- Notes as MDX: problem → naive approach → what breaks → fix → cost of the fix
- Landing page: the app working above the fold, the depth linked below it
- README rewritten as an index into the Lab and the Notes

**Done when:** every Lab topic has a working failure toggle, and a first-time visitor can reach a full explanation of any technique within two clicks of the landing page.

---

## M9 — Post-1.0

Not scheduled. Ordered by likely value.

1. **Typesense adapter** behind an environment flag, with the IR-to-engine mapping documented as a table, plus what the engine cannot express.
2. **Hybrid retrieval** — precomputed embeddings, vector similarity, reciprocal rank fusion against the BM25 list, with a Lab page showing where each retrieval mode wins and loses.
3. **Postgres full-text adapter** as the "you may not need a search engine" argument, with a fair benchmark against the alternatives.
4. **Personalization hooks** — session-derived boosts, with the filter-bubble trade-off written up honestly.
5. **Merchandising layer** — pinned results, query redirects, and a read-only view of the rules.
6. **Multi-language analysis** — per-language stemming and tokenization, including a CJK case where whitespace tokenization fails outright.

---

## Sequencing notes

**Why the URL layer comes first.** Every later feature serializes into it. Building facets or autocomplete before the URL contract means retrofitting state into a URL after components already own it, which is the single most expensive mistake available here.

**Why ranking comes after the query language.** Ranking is only interesting once queries are structured; tuning weights against bare free text does not demonstrate much.

**Why accessibility is a milestone and also not.** M7 is where it gets *gated*, but every prior milestone has a11y requirements in its definition of done. A dedicated late milestone that is the first time anyone thinks about it would be the standard way this fails.

**What is deliberately last.** The Lab and the Notes come after the App works, because they document real behavior. Writing them earlier means writing them twice.
