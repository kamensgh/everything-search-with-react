# SearchLab

A search engineering showcase. One interface that searches **Jobs, Companies, and Candidates** — with autocomplete, faceted filters, URL-synced state, and custom relevance scoring — and a **"How it works" panel** that shows the MongoDB pipeline it just ran, the indexes it hit, the score breakdown for the top result, and the latency.

Most search demos show you the results. This one shows you the machine.

> **Status:** planning. The documents below are complete; implementation starts at Phase 1.

## The constraint

The search layer is **pure MongoDB** — no Elasticsearch, no Meilisearch, no Atlas Search. That is deliberate. A managed engine would answer the interesting questions for us and leave nothing to show. Working inside Mongo's limits is what forces the engineering into the aggregation pipeline, where it can be made visible.

It also costs something real: `$text` has no typo tolerance, and no amount of pipeline work changes that. The mitigations (a suggestions dictionary, a regex fallback ladder, did-you-mean) are partial, and the docs say where they run out.

## What it demonstrates

| Area | The part that is actually hard |
| --- | --- |
| **Multi-entity search** | Scores from different collections are not comparable — the global tab merges by reciprocal rank fusion, not by sorting raw scores |
| **Autocomplete** | An *anchored* regex on a pre-folded field uses an index; adding `$options: "i"` turns it into a collection scan |
| **Race conditions** | Debounce, `AbortController`, and a sequence guard close three different failures; only the last one guarantees correctness |
| **Facets** | Disjunctive counting, so selecting one skill does not zero out every other skill |
| **URL state** | Short keys, canonical order, coerced on garbage, correct under back and forward, deep-linkable |
| **Relevance** | Title, skills, description, recency, and popularity, weighted, additive, and shown as a breakdown that sums |
| **Zero results** | A four-rung fallback ladder ending in did-you-mean, plus one-click removal of the filter most responsible |
| **The panel** | It renders the exact pipeline object that executed — not a hand-written description that can drift |

## Documents

- **[PRD](docs/PRD.md)** — product definition, the ten core features as requirements, edge cases, success metrics, honest caveats.
- **[Search Spec](docs/SEARCH-SPEC.md)** — URL parameter contract, API contracts, facet semantics with the `$facet` shape, scoring formula, event schema. Read this before writing code.
- **[Data Model](docs/DATA-MODEL.md)** — collections, index plan, and the Mongo constraints that shape everything: one text index per collection, `$text` must be stage one, `$facet` branches cannot use indexes.
- **[Architecture](docs/ARCHITECTURE.md)** — stack with rationale, repo layout, request flow, testing, security, and a twelve-entry decision record.
- **[Roadmap](docs/ROADMAP.md)** — seven phases with acceptance criteria.

## Stack

**Frontend** React 19 · TypeScript strict · Vite · Tailwind · React Router · TanStack Query · use-debounce
**Backend** FastAPI · Pydantic v2 · Motor
**Database** MongoDB 7 — text indexes, compound filter indexes, `$facet` aggregation, a `suggestions` dictionary, and a `search_events` collection
**Testing** pytest + testcontainers (real Mongo, never a mock) · Vitest · Playwright · axe-core

## Dataset

~5,000 jobs, ~1,000 companies, ~2,000 candidates, generated deterministically from a fixed seed — with typos, near-duplicates, missing fields, accented names, and Zipf-distributed skills and click counts injected on purpose. Clean data makes search work look trivial.

Candidate profiles are entirely synthetic. No scraping, no real people.

## License

MIT — see [LICENSE](LICENSE).
