# Roadmap — SearchLab

**Status:** Draft v2
**Companions:** [PRD.md](./PRD.md) · [SEARCH-SPEC.md](./SEARCH-SPEC.md) · [DATA-MODEL.md](./DATA-MODEL.md) · [ARCHITECTURE.md](./ARCHITECTURE.md)

Seven phases. Each ends with something demoable and deployed — no phase is plumbing that only pays off later.

---

## Phase 1 — Foundation

**Goal:** the repository, the data, and the gates, before there is anything to gate.

- Repo structure: `api/` (FastAPI + Motor + Pydantic v2), `web/` (Vite + React 19 + TS strict + Tailwind), `scripts/`, `fixtures/`
- Docker Compose for local Mongo; `.env.example`; a one-command dev startup
- Pydantic models for Job, Company, Candidate matching [DATA-MODEL §2](./DATA-MODEL.md#2-document-shapes)
- `scripts/seed.py` — deterministic, ~5k jobs / 1k companies / 2k candidates, with the injected pathologies from DATA-MODEL §4
- `scripts/reindex.py` — folded fields, suggestions build, index assertions
- All indexes from DATA-MODEL §3, asserted on API startup
- CI: ruff + mypy + pytest, eslint + tsc + vitest, on every PR
- Dark theme shell with a light toggle, and the split layout in place with placeholder panes

**Done when:** `docker compose up && python scripts/seed.py` produces a byte-identical dataset from a fixed seed, every index exists, and CI is green.

---

## Phase 2 — Core search

**Goal:** query in, ranked results out, across three entity types.

- Text indexes live; `GET /api/search` with `q`, `t`, `p`, `n`
- Pipeline builder as pure functions: `$match` → `$addFields` → `$facet` (results and total only for now)
- Result cards per entity, tabs with per-tab counts, pagination
- TanStack Query wiring with previous-data retention

**Done when:** searching "react" returns sensible ranked results on all three tabs, one round trip serves results and total, and the pipeline builder has snapshot tests.

---

## Phase 3 — Filters and URL sync

**Goal:** the load-bearing contract. Everything after this serializes into it.

- Facet aggregation: one `$facet` branch per facet, **disjunctive** for multi-select
- Filter UI for all three entity sets, with chips, clear-all, show-more, in-facet search
- URL layer on both sides — `url-state.ts` and `params.py` — sharing one fixture file
- Canonicalization, coercion of invalid input, push/replace semantics from [SEARCH-SPEC §1.5](./SEARCH-SPEC.md#15-history-semantics)
- Tab switching that keeps `q`, drops inapplicable filters, and says how many

**Done when:** a deep link with six filters restores exactly, back and forward reverse every step, disjunctive counts match a brute-force reference over 500 random states, and both URL parsers pass the same fixture file.

---

## Phase 4 — Autocomplete and trending

**Goal:** the surface users touch first.

- `suggestions` collection built by reindex; `GET /api/suggest` using the anchored regex on `term_folded`
- `use-suggestions`: 250 ms debounce, `AbortController`, monotonic sequence guard, IME gating, 2-character minimum
- ARIA combobox with the full keyboard model; `/` to focus
- Recent searches in `localStorage`, clearable
- `POST /api/events` and the client events module using `sendBeacon`
- `GET /api/trending` — 7-day window, zero-result queries excluded, 5-minute cache
- Empty query renders trending queries and popular results

**Done when:** the suggest endpoint is under 40 ms p95 with an index-backed scan (proved by explain, not asserted), a throttled-network Playwright test proves no stale suggestion ever renders, and the empty state is never empty.

---

## Phase 5 — Relevance and zero results

**Goal:** make ranking deliberate, and make failure recoverable.

- Weighted scoring in `$addFields`, weights loaded from the `config` collection
- Deterministic tie-breaking ending on `_id`
- Reciprocal rank fusion for the Global tab
- The fallback ladder: relaxed filters → escaped prefix regex → did-you-mean from the dictionary, with `meta.strategy` surfaced in the UI
- One-click removal of the filter most responsible for zero results
- Highlighting: server-generated snippets, escaped, `<mark>` only, sanitizer allowlist on the client
- `fixtures/golden-queries.json` with graded judgments; `scripts/relevance.py` computing NDCG@10; CI gate against a committed baseline

**Done when:** a deliberately bad weight change fails CI with a per-query diff, every golden zero-result query offers a working recovery, and no golden query returns a bare empty state.

---

## Phase 6 — "How it works" panel and analytics

**Goal:** the differentiator. Do not ship without this — it is what separates the project from a competent CRUD search.

- `explain.py`: capture `explain("executionStats")`, parse stage / index / keys examined / docs examined / millis, sanitize, cache 60 s per pipeline shape, gate on `hiw=1`
- Panel UI: pipeline with syntax highlighting, index usage table, scoring breakdown for the top result, latency split into db and serialize, and generated notes about the constraints that shaped the pipeline
- Test asserting the displayed pipeline is *identical* to the executed one, and that no credentials appear in the payload
- Analytics route: popular queries, zero-result queries, latency p50/p95, CTR by position
- A/B toggle between two ranking profiles with the ranking difference visible

**Done when:** the panel's pipeline is provably the executed object, explain overhead is reported and under 20 ms, and an engineer can read the panel and correctly describe what the database did.

---

## Phase 7 — Polish

**Goal:** make it read like a case study rather than a demo.

- Keyboard shortcuts complete, with a `?` sheet
- Empty, loading, and error states for every surface; skeletons matched to real layout so nothing shifts
- Per-IP token bucket on every endpoint, with the typed `rate_limited` error rendered in place
- Full axe pass across every route in three states; manual screen-reader walkthrough written up
- Lighthouse CI against the budgets in [PRD §10](./PRD.md#10-success-metrics)
- README rewritten as a case study: the problem, the constraint, the pipeline, the trade-offs, the numbers, and the honest caveats
- Deploy: static frontend, containerized API, Mongo Atlas, single region

**Done when:** every budget passes on a cold deploy, axe reports zero violations, and the README stands on its own without the app running.

---

## After v1

Backlogged in [PRD §11](./PRD.md#11-backlog--after-v1), ordered by value. The strongest follow-up is **`/compare`** — the same query run against Mongo text search, Atlas Search, and Meilisearch side by side, with latency and a result-set diff. It is the natural sequel to the panel: having shown how one engine works, show what changes when you swap it. Out of scope for v1 because it needs two more hosted services and doubles the surface to keep honest.

---

## Sequencing notes

**Why filters come before autocomplete.** Autocomplete is more fun and more visible, but every filter serializes into the URL, and retrofitting URL state after components own it is the most expensive mistake available here. Phase 3 is the one that has to be right.

**Why the panel is Phase 6 and not Phase 2.** It reports on real behavior. Built before the pipeline settles, it would be rewritten with every change. Built after, it is a read-only view of work already done — but it is not optional, and it is not "if there is time." It is the reason the project is worth showing.

**Why relevance precedes the panel.** The scoring breakdown is half the panel's value, so the scoring has to exist and be trustworthy first.

**Accessibility is in Phase 7 and also in every phase.** Phase 7 is where it gets *gated*. Every prior phase carries a11y requirements in its own definition of done — the standard way this fails is a late accessibility milestone that is the first time anyone thinks about it.
