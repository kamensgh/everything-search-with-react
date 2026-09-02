# Everything Search

A reference implementation of production-grade search UX, built in React.

One deployed app that demonstrates how search actually works — instant autocomplete, a query language, faceted filtering, URL-driven state, relevance tuning, and the measurement loop around all of it — with the trade-offs behind each decision written down.

> **Status:** planning. The documents below are complete; implementation starts at M0.

## What it covers

| Area | The interesting part |
| --- | --- |
| **Autocomplete** | Race conditions, debounce vs. abort, IME composition, the ARIA combobox pattern |
| **Query language** | `field:value`, ranges, negation, phrases — parsed into an AST, with error recovery instead of exceptions |
| **Facets** | Disjunctive counting, so selecting one brand does not zero out every other brand |
| **URL state** | The URL as single source of truth: canonical, validated, server-renderable, back-button correct |
| **Ranking** | BM25 with field boosts, typo tolerance, freshness and popularity signals, and a "why this result" panel |
| **Results** | Snippets, skeletons that do not shift layout, and a zero-result state you can actually recover from |
| **Performance** | Web Worker scoring, IR-hashed caching, prefetch on intent, budgets enforced in CI |
| **Accessibility** | Keyboard-complete, screen-reader tested, zero axe violations as a build gate |
| **Measurement** | CTR@k, MRR, zero-result rate, and an NDCG gate that fails the build on a relevance regression |

## Documents

- **[PRD](docs/PRD.md)** — what this is, who it is for, the capability requirements, success metrics, and non-goals.
- **[Search Spec](docs/SEARCH-SPEC.md)** — the three contracts: URL parameters, query grammar and IR, provider wire format. Read this before writing code.
- **[Architecture](docs/ARCHITECTURE.md)** — stack, repository layout, data flow, testing strategy, and the decision record.
- **[Roadmap](docs/ROADMAP.md)** — nine milestones, each independently demoable, with acceptance criteria.

## Approach

Three surfaces, one codebase:

- **The App** (`/search`) — federated search across five entity types over ~50,000 synthetic documents. Every technique has to work here, not just in isolation.
- **The Lab** (`/lab/:topic`) — each technique on its own, with a toggle that reintroduces the naive implementation so the failure is visible.
- **The Notes** (`/notes/:slug`) — problem, naive approach, what breaks, the fix, and what the fix costs.

The search core (`packages/search-core`) imports nothing from React or Next.js. Parsing, URL canonicalization, ranking, and facet math are pure functions tested without a DOM, so they can be lifted into another project.

## Stack

Next.js 15 (App Router) · TypeScript strict · Tailwind · Radix primitives · TanStack Query · Zod · Orama (in-memory index, Web Worker) · Vitest · Playwright · axe-core

Rationale for each choice, and the alternatives rejected, is in the [decision record](docs/ARCHITECTURE.md#8-decision-record).

## License

MIT — see [LICENSE](LICENSE).
