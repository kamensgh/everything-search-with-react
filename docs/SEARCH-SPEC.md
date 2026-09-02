# Search Spec

**Status:** Draft v1 · Contract version `v1`
**Scope:** query grammar, URL parameter contract, facet semantics, wire formats.

This is the document to read before writing code. Everything else in the app is a consumer of these three contracts: the **URL**, the **query IR**, and the **provider response**.

```
URL  ──parse──▶  SearchState  ──compile──▶  SearchQuery (IR)  ──adapter──▶  Engine
                      ▲                                                       │
                      └──────────── SearchResponse ◀────────normalize─────────┘
```

---

## 1. URL parameter contract

The URL is the single source of truth. Every piece of search state is representable in it, and the app is fully reconstructible from it alone. This is what makes a search shareable, bookmarkable, server-renderable, and correct under back/forward.

### 1.1 Parameters

| Param | Type | Default | Example | Notes |
| --- | --- | --- | --- | --- |
| `q` | string | `""` | `q=wireless+keyboard` | Raw user text, including any operator syntax |
| `type` | enum | `all` | `type=products` | Active entity tab: `all` \| `people` \| `docs` \| `products` \| `repos` \| `media` |
| `f` | repeated | — | `f=brand:acme,zenith` | Facet selection, one param per facet, values comma-joined |
| `r` | repeated | — | `r=price:10..250` | Range facet, `min..max`, either side may be empty (`r=price:100..`) |
| `sort` | enum | `relevance` | `sort=date_desc` | `relevance` \| `date_desc` \| `date_asc` \| `price_asc` \| `price_desc` \| `rating_desc` |
| `page` | int ≥ 1 | `1` | `page=3` | 1-based, human-facing |
| `size` | enum int | `20` | `size=50` | One of `10` \| `20` \| `50` \| `100` |
| `view` | enum | `list` | `view=grid` | `list` \| `grid` \| `compact` |
| `mode` | enum | `pages` | `mode=infinite` | Result loading mode: `pages` \| `more` \| `infinite` |
| `debug` | flag | off | `debug=1` | Reveals score explain panels and the parsed AST |

### 1.2 Canonicalization rules

Two searches that mean the same thing must serialize to the same string. Without this, caching, deduplication, and analytics all leak.

1. **Omit defaults.** `page=1`, `size=20`, `sort=relevance`, `view=list`, `mode=pages` never appear.
2. **Fixed parameter order:** `q`, `type`, `f` (alphabetical by facet name), `r` (alphabetical), `sort`, `page`, `size`, `view`, `mode`, `debug`.
3. **Sort values within a facet** lexicographically, so `f=brand:zenith,acme` canonicalizes to `f=brand:acme,zenith`.
4. **Encoding:** `encodeURIComponent` per value, but restore `:` and `,` as structural characters — they are separators, not data. A facet *value* containing `,` or `:` is percent-encoded (`%2C`, `%3A`); the parser decodes only after splitting.
5. **Spaces** in `q` serialize as `+`, decoded on read.
6. **Trim and collapse** whitespace in `q`; an all-whitespace `q` is dropped entirely.

The function pair is `serializeSearchState(state): string` and `parseSearchState(searchParams): SearchState`, and the property test that guards them is: `parse(serialize(s)) === s` for any valid state, and `serialize(parse(url))` is idempotent under a second pass.

### 1.3 Validation

Every parameter is validated by a Zod schema on both server and client. Invalid values do not throw — they fall back to the default and record a `param_coerced` event. Specifically:

- `page=abc`, `page=0`, `page=-5`, `page=1e9` → `1` (and `page` above the last available page clamps down after the response is known).
- `size=37` → `20`.
- Unknown facet name, or a value not in the facet's domain → dropped from the state.
- `r=price:500..10` (inverted) → swapped.
- Unknown parameters are preserved but ignored, so tracking parameters like `utm_*` do not break canonicalization; they are excluded from the cache key.

A URL is untrusted input. The rule is that no combination of parameters can produce an exception, an unbounded query, or an injected value reaching the provider — the IR is constructed from validated primitives only, never from string concatenation.

### 1.4 History semantics

| User action | History op | Reason |
| --- | --- | --- |
| Typing in the search box | `replace` (debounced) | 30 keystrokes must not be 30 back-button presses |
| Submitting a search (Enter, or selecting a suggestion) | `push` | A deliberate step the user expects to undo |
| Applying or removing a facet | `push` | Same |
| Changing sort, view, page size | `push` | Same |
| Pagination | `push` | Back should return to the previous page of results |
| Infinite scroll loading page N | `replace` with `page=N` | Restores position on return without stacking history entries |
| Clearing all filters | `push` | One undo restores the whole filter set |

Any state change resets `page` to `1` — except a page change itself. Scroll position is restored per history entry; new searches scroll to the top of the results region and move focus there.

### 1.5 Versioning

Serialized URLs are a public contract; links get pasted into documents and live for years. Changes follow these rules:

- **Additive** parameters are free.
- **Renaming or removing** a parameter requires a migration in `parseSearchState` that reads the old form and rewrites the URL with `replace` on first load.
- Contract version bumps are recorded in this file's changelog, not encoded in the URL.

---

## 2. Query grammar

Free text is the default. Operators are a power-user layer that must never punish an ordinary user who types a quote or a hyphen.

### 2.1 Grammar (EBNF)

```ebnf
query      = expr* ;
expr       = or_expr ;
or_expr    = and_expr , { "OR" , and_expr } ;
and_expr   = unary , { [ "AND" ] , unary } ;   (* juxtaposition = AND *)
unary      = [ "-" | "NOT" ] , primary ;
primary    = group | field_expr | phrase | term ;
group      = "(" , expr , ")" ;
field_expr = field , ":" , ( range | phrase | term ) ;
range      = ( ">" | ">=" | "<" | "<=" ) , value
           | value , ".." , value
           | value , ".."
           | ".." , value ;
phrase     = '"' , { char - '"' } , '"' ;
term       = { char - ( " " | "(" | ")" | ":" ) }+ ;
field      = letter , { letter | digit | "_" } ;
```

Operator precedence, tightest first: grouping → negation → AND → OR.

### 2.2 Examples

| Input | Meaning |
| --- | --- |
| `wireless keyboard` | Both terms, implicit AND, scored by BM25 |
| `"wireless keyboard"` | Exact phrase, adjacent terms |
| `keyboard -logitech` | Contains `keyboard`, excludes `logitech` |
| `brand:acme` | Field-scoped term |
| `author:"ada lovelace"` | Field-scoped phrase |
| `price:>50` | Numeric comparison |
| `price:10..250` | Inclusive range |
| `updated:2024-01-01..` | Open-ended date range |
| `(rust OR go) type:repos stars:>1000` | Grouping across a field filter |
| `type:docs "index merge" -draft` | The realistic power query |

### 2.3 Error tolerance

The parser never throws to the UI. It recovers, and it tells the user what it did.

| Malformed input | Behavior |
| --- | --- |
| `wireless "keyboard` (unbalanced quote) | Treat the trailing quote as literal text; hint: "unmatched quote" |
| `price:>` (dangling operator) | Drop the clause, keep `price` as a bare term |
| `brand:` (empty value) | Ignore; trigger value autocomplete for `brand` |
| `unknownfield:value` | Treat the whole token as free text `unknownfield:value`; hint offers the closest known field |
| `((a OR b)` (unbalanced paren) | Auto-close at end of input |
| `a OR OR b` | Collapse repeated operators |
| Query > 512 chars | Truncate at a token boundary, warn |
| More than 32 clauses | Reject the excess clauses, warn — this is the DoS bound |

Every recovery produces a `ParseDiagnostic { severity, message, span }`, rendered as a non-blocking hint under the input and highlighted in the chip strip. Diagnostics never block submission.

### 2.4 Field registry

Fields are declared, not free-form, so autocomplete and validation both work from one source:

```ts
type FieldDef = {
  name: string;                 // "price"
  label: string;                // "Price"
  kind: 'text' | 'keyword' | 'number' | 'date' | 'boolean';
  entityTypes: EntityType[];    // which tabs it applies to
  values?: () => Promise<string[]>;  // for keyword fields: value autocomplete
  aliases?: string[];           // "cost" → "price"
};
```

Typing `pri` in field position suggests `price:`; typing `price:` suggests the top values with counts. An alias rewrites silently and shows the canonical form in the chip.

### 2.5 Intermediate representation

The AST compiles to a flat, engine-agnostic IR. Adapters translate the IR, never the raw string — that is what keeps injection impossible and makes a second engine a day of work instead of a rewrite.

```ts
type SearchQuery = {
  version: 'v1';
  text: string;                    // free-text residue, after operators are extracted
  must: Clause[];                  // AND
  should: Clause[];                // OR groups
  mustNot: Clause[];               // negations
  filters: Filter[];               // from URL facets — never scored, always cacheable
  sort: SortSpec;
  page: { from: number; size: number };
  facets: FacetRequest[];
  options: { typoTolerance: boolean; synonyms: boolean; profile: string };
};

type Clause =
  | { kind: 'term'; field?: string; value: string; boost?: number }
  | { kind: 'phrase'; field?: string; value: string; slop?: number }
  | { kind: 'range'; field: string; gte?: number | string; lte?: number | string }
  | { kind: 'bool'; op: 'or' | 'and'; clauses: Clause[] };
```

Two properties hold: the IR is serializable (it *is* the cache key, hashed), and `compile(parse(text))` is pure — no I/O, no clock, no randomness — so it is trivially testable.

---

## 3. Facet semantics

### 3.1 Combination rules

- **Within one facet:** OR. Selecting `brand:acme` and `brand:zenith` matches either.
- **Across facets:** AND. `brand:acme` plus `color:black` matches both.
- **Ranges:** inclusive on both ends, AND with everything else.
- **Hierarchy:** selecting a parent category matches all descendants; the path is stored as `f=category:electronics/audio/headphones` and rendered as a breadcrumb.

This is stated in the UI, because users otherwise assume AND everywhere and are confused when counts grow.

### 3.2 Disjunctive faceting

This is the detail most implementations get wrong, and it is a headline Lab topic.

When a multi-select facet has a selection, its own counts must be computed against a query with that facet's filter **removed**. Otherwise, after selecting `brand:acme`, every other brand shows `0` and the user cannot add a second brand without clearing the first.

```
counts(facet F) = aggregate over docs matching (query AND all filters EXCEPT F's own)
counts(single-select facet) = aggregate over docs matching (query AND all filters)
```

The cost is one extra aggregation pass per multi-select facet. In the in-memory provider this is done with a per-facet bitset intersection: compute the filter bitsets once, then for facet F intersect all bitsets except F's. Real engines expose this directly — Typesense and Meilisearch compute it by default; Elasticsearch needs a `post_filter` plus per-facet filtered aggregations.

### 3.3 Display rules

- Selected values pin to the top of the list, in selection order, and stay there while counts update.
- Unselected values sort by count descending, then label ascending as the tie-break, so ordering is deterministic.
- Zero-count values render disabled, not hidden — a list that shrinks under the cursor causes misclicks.
- Facets with more than 8 values collapse to the top 8 plus "Show all (N)"; more than 20 values also get an in-facet search box.
- Every facet renders its own count of applied selections in the header, so a collapsed facet never hides active state.

---

## 4. Wire format

### 4.1 Endpoints

| Endpoint | Purpose | Cache |
| --- | --- | --- |
| `GET /api/search` | Full results, facets, diagnostics | `s-maxage=60, stale-while-revalidate=300` on anonymous queries |
| `GET /api/suggest` | Autocomplete only, small and fast | `s-maxage=300` |
| `GET /api/entity/:type/:id` | Single document for prefetch on hover | `s-maxage=600` |

Both search endpoints take the same URL parameters as §1, so a page URL maps to an API URL by prefix substitution. That symmetry means a user can inspect exactly what the page requested.

### 4.2 Response shape

```ts
type SearchResponse = {
  query: { raw: string; parsed: SearchQuery; diagnostics: ParseDiagnostic[] };
  hits: Hit[];
  total: { value: number; relation: 'eq' | 'gte' };  // 'gte' when the count is capped
  facets: Facet[];
  suggestions?: { didYouMean?: string; relaxedQuery?: string };
  timing: { totalMs: number; searchMs: number; facetMs: number };
  meta: { provider: string; profile: string; cached: boolean };
};

type Hit = {
  id: string;
  type: EntityType;
  score: number;
  fields: Record<string, unknown>;
  highlights: Record<string, string[]>;   // pre-escaped, <mark> only
  explain?: ScoreExplanation;             // present when debug=1
};

type Facet = {
  name: string;
  label: string;
  kind: 'single' | 'multi' | 'hierarchy' | 'range' | 'toggle' | 'rating';
  values: Array<{ value: string; label: string; count: number; selected: boolean }>;
  stats?: { min: number; max: number };   // range facets
  truncated: boolean;
};
```

`total.relation` exists because counting every match is expensive at scale; past a cap the honest answer is "more than 10,000", and the UI must render that rather than a fake precise number.

Highlights arrive pre-escaped from the server with `<mark>` as the only permitted tag, and the client renders them through a sanitizer allowlist. Highlighting user text is the most common XSS hole in search UIs.

### 4.3 Errors

Errors are typed and rendered in place — the results region shows the error, the rest of the page keeps working.

```ts
type SearchError = {
  code: 'invalid_query' | 'provider_unavailable' | 'timeout' | 'rate_limited' | 'internal';
  message: string;        // safe to display
  retryable: boolean;
  retryAfterMs?: number;
};
```

A provider timeout at 2s returns partial results if any are available, flagged `partial: true`, rather than failing the whole request.

---

## 5. Autocomplete contract

Suggestions are a union, so one list can mix kinds without the UI guessing:

```ts
type Suggestion =
  | { kind: 'completion'; text: string; score: number }
  | { kind: 'entity'; id: string; type: EntityType; title: string; subtitle?: string }
  | { kind: 'scope'; type: EntityType; text: string }      // "keyboard in Products"
  | { kind: 'recent'; text: string; at: number }           // client-only, never sent
  | { kind: 'field'; field: string; value?: string };      // operator assistance
```

Ordering and caps: recent (max 3, zero-query only) → completions (max 5) → entities (max 4) → scopes (max 2). The list is capped at 10 total, because a longer list measurably slows selection.

**Race handling.** Each request carries a monotonically increasing sequence number. A response with a sequence lower than the last applied one is discarded, not rendered. This is separate from cancellation — `AbortController` reduces wasted work, but only the sequence check guarantees correctness, since an aborted request may still have been in flight when its response was already queued.

**Timing.** Debounce 150ms, but bypass the debounce when the input is emptied (show zero-query state immediately) and when a suggestion is selected. Minimum query length for a remote suggest call is 2 characters; below that, only recents and popular queries show.

---

## 6. Ranking profiles

A profile is a named, versioned set of weights, so an experiment is a data change and the A/B toggle is a parameter, not a branch.

```ts
type RankingProfile = {
  id: string;                       // "default" | "freshness-heavy" | "popularity-heavy"
  fieldBoosts: Record<string, number>;   // { title: 3, tags: 2, body: 1 }
  typoTolerance: { minTermLength: number; maxEdits: number };  // e.g. len<4 → 0, <8 → 1, else 2
  freshness?: { field: string; halfLifeDays: number; weight: number };
  popularity?: { field: string; weight: number; transform: 'log' | 'linear' };
  phraseBoost: number;              // exact phrase match multiplier
  tieBreakers: string[];            // ['score', 'popularity', 'id'] — 'id' last, for determinism
};
```

Final score:

```
score = bm25(query, doc, fieldBoosts)
      × phraseBoost^(exact phrase matched)
      × (1 + freshness.weight × exp(-ln2 × ageDays / halfLifeDays))
      × (1 + popularity.weight × log1p(popularity) / log1p(maxPopularity))
```

Multiplicative rather than additive, so signals compose without one term's scale swamping the others. Every factor is shown in the explain panel with its computed value, which is the only honest way to demonstrate relevance work.

`tieBreakers` ending in `id` matters more than it looks: without a deterministic final sort key, two documents with identical scores can swap order between requests, and the result is items that appear to jump around during pagination.

---

## 7. Changelog

| Version | Date | Change |
| --- | --- | --- |
| v1 | 2026-09-02 | Initial contract |
