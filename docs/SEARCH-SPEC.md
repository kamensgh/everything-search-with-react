# Search Spec — SearchLab

**Status:** Draft v2 · Contract version `v1`
**Scope:** URL parameters, API contracts, facet semantics, scoring, suggestions, events.

Read this before writing code. Everything in the app is a consumer of three contracts: the **URL**, the **API**, and the **event schema**.

```
URL ──parse+validate──▶ SearchState ──build──▶ Mongo pipeline ──▶ Atlas/Mongo
        ▲                                                            │
        └────────────── SearchResponse ◀────────shape────────────────┘
```

---

## 1. URL contract

The URL is the only source of truth for search state. Keys are short, because a URL with six filters still has to survive being pasted into Slack.

### 1.1 Global parameters

| Key | Meaning | Type | Default | Example |
| --- | --- | --- | --- | --- |
| `q` | Query text | string | `""` | `q=react+engineer` |
| `t` | Active tab | enum | `all` | `t=jobs` — `all` \| `jobs` \| `co` \| `cand` |
| `p` | Page, 1-based | int ≥ 1 | `1` | `p=3` |
| `n` | Page size | enum int | `20` | `n=50` — `10` \| `20` \| `50` |
| `s` | Sort | enum | `rel` | `s=new` — `rel` \| `new` \| `salary` \| `pop` |
| `hiw` | "How it works" panel open | flag | see §1.5 | `hiw=1` |

### 1.2 Filter parameters by tab

Multi-value filters are comma-joined. Range filters use `min..max` with either bound optional.

**Jobs (`t=jobs`)**

| Key | Filter | Kind | Example |
| --- | --- | --- | --- |
| `role` | Role family | multi | `role=frontend,fullstack` |
| `l` | Location | multi | `l=accra,remote` |
| `sal` | Salary range, USD/yr | range | `sal=80000..140000` |
| `w` | Work mode | multi | `w=remote,hybrid` |
| `exp` | Experience level | multi | `exp=mid,senior` |
| `sk` | Skills | multi | `sk=react,typescript` |

**Companies (`t=co`)**

| Key | Filter | Kind | Example |
| --- | --- | --- | --- |
| `ind` | Industry | multi | `ind=fintech` |
| `sz` | Headcount band | multi | `sz=51-200,201-500` |
| `l` | HQ location | multi | `l=lagos` |
| `fund` | Funding stage | multi | `fund=seed,series-a` |

**Candidates (`t=cand`)**

| Key | Filter | Kind | Example |
| --- | --- | --- | --- |
| `sk` | Skills | multi | `sk=python,fastapi` |
| `yrs` | Years of experience | range | `yrs=3..8` |
| `l` | Location | multi | `l=nairobi` |
| `av` | Availability | multi | `av=immediate,notice-30` |

`l` and `sk` are intentionally reused across tabs — the active tab determines which field they bind to. This keeps URLs short and makes a tab switch preserve the filters that still mean something.

**Global tab (`t=all`)** accepts `q` and `s` only. Entity-specific filters do not apply; switching to `all` drops them with a toast naming the count.

### 1.3 Canonicalization

Two searches that mean the same thing must serialize identically, or caching, deduplication, and analytics all leak.

1. **Omit defaults.** `p=1`, `n=20`, `s=rel`, `t=all` never appear.
2. **Fixed key order:** `q`, `t`, then filter keys alphabetically, then `s`, `p`, `n`, `hiw`.
3. **Sort and dedupe values** within a multi-value filter: `sk=typescript,react,react` → `sk=react,typescript`.
4. **Encoding:** each value is percent-encoded individually, then joined with `,`. A value containing a comma encodes it as `%2C`; the parser splits before decoding.
5. **Normalize `q`:** trim, collapse internal whitespace, cap at 200 characters. An all-whitespace `q` is dropped.
6. **Drop filters that do not apply** to the active tab.

The two functions are `parseSearchState(searchParams)` and `serializeSearchState(state)`, and the property that guards them: `parse(serialize(s))` deep-equals `s` for any valid state, and serializing twice is idempotent.

### 1.4 Validation

Every parameter passes through a Zod schema on the client and the equivalent Pydantic model on the server. Invalid input coerces to a default and records a `param_coerced` event — it never throws.

| Input | Result |
| --- | --- |
| `p=abc`, `p=0`, `p=-5` | `1` |
| `p=99999` beyond the last page | clamped after the response is known |
| `n=37` | `20` |
| `sal=140000..80000` (inverted) | bounds swapped |
| `exp=wizard` (not in the domain) | dropped |
| `sk=` + 400 values | capped at 20 values per filter |
| `q` over 200 characters | truncated at a word boundary |
| Unknown keys (`utm_source`) | preserved in the URL, excluded from the cache key, never sent to the API |

The rule the server enforces: **no user string is ever concatenated into a query document.** Filter values become typed comparisons against enum domains; `q` reaches Mongo only as a `$text` search string or, in the regex fallback, after `re.escape` with an anchor and a length cap.

### 1.5 History semantics

| Action | History op | Why |
| --- | --- | --- |
| Typing | `replace`, debounced | 30 keystrokes must not be 30 back presses |
| Submitting (Enter or suggestion click) | `push` | A deliberate step |
| Applying or removing a filter | `push` | Same |
| Changing sort, page size, tab | `push` | Same |
| Pagination | `push` | Back returns to the previous page |
| Toggling the panel | `replace` | A view preference, not a navigation step |
| Clearing all filters | `push` | One undo restores the set |

Any change other than pagination resets `p` to 1. Scroll position restores per history entry; a new search scrolls the results region to top and moves focus to the results heading.

The panel's default state is remembered in `localStorage` — open on first visit, respecting the user's last choice afterward. An explicit `hiw` in the URL always wins, so a shared link reproduces what the sender saw.

---

## 2. API contract

FastAPI, JSON, no authentication. Every endpoint takes the same short keys as §1, so a page URL maps to an API URL by prefix substitution — a reader can inspect exactly what the page requested.

| Endpoint | Purpose | Rate limit (per IP) |
| --- | --- | --- |
| `GET /api/search` | Results, facets, total, timing, optional explain | 30 / 10s |
| `GET /api/suggest` | Typeahead only — small and fast | 60 / 10s |
| `GET /api/trending` | Trending queries and popular results | 30 / 10s |
| `GET /api/entity/{type}/{id}` | Detail view | 60 / 10s |
| `POST /api/events` | Event ingestion, `sendBeacon` friendly | 120 / 10s |

### 2.1 `GET /api/search`

```jsonc
{
  "query": { "raw": "react engineer", "normalized": "react engineer", "tab": "jobs" },
  "hits": [
    {
      "id": "65f...",
      "type": "job",
      "score": 8.42,
      "fields": { "title": "Senior React Engineer", "company_name": "Zenith Labs", "location": "Remote",
                  "salary_min": 90000, "salary_max": 140000, "posted_at": "2026-08-14T00:00:00Z" },
      "highlights": { "title": ["Senior <mark>React</mark> <mark>Engineer</mark>"],
                      "description": ["… building <mark>React</mark> interfaces for …"] }
    }
  ],
  "total": { "value": 284, "relation": "eq" },
  "facets": [
    { "key": "exp", "label": "Experience level", "kind": "multi", "truncated": false,
      "values": [ { "value": "senior", "label": "Senior", "count": 118, "selected": true },
                  { "value": "mid",    "label": "Mid",    "count": 96,  "selected": false } ] }
  ],
  "suggestions": { "did_you_mean": null, "relaxed_query": null },
  "timing": { "total_ms": 41, "db_ms": 33, "serialize_ms": 6 },
  "explain": null,
  "meta": { "strategy": "text", "profile": "default", "cached": false }
}
```

`total.relation` is `"eq"` at this dataset size. It exists because counting every match stops being free as a corpus grows; past a cap the honest answer is `"gte"` with a capped value, and the UI renders "10,000+" rather than inventing precision.

`meta.strategy` names which rung of the fallback ladder produced these results: `text`, `relaxed`, or `suggested`. The UI tells the user when they are not seeing a straight text match.

### 2.2 `explain`, present only when `hiw=1`

This is the payload behind the "How it works" panel.

```jsonc
{
  "pipeline": [
    { "$match": { "$text": { "$search": "<q>" }, "status": "open" } },
    { "$addFields": { "text_score": { "$meta": "textScore" } } },
    { "$addFields": { "score": "<scoring expression — see §5>" } },
    { "$facet": { "results": ["…"], "total": ["…"], "f_exp": ["…"], "f_sk": ["…"] } }
  ],
  "index_usage": [
    { "stage": "IXSCAN", "index": "jobs_text_idx", "keys_examined": 1204,
      "docs_examined": 284, "docs_returned": 284, "millis": 21 }
  ],
  "scoring": {
    "hit_id": "65f...",
    "components": { "text": 3.10, "title": 3.00, "skills": 1.00, "description": 0.42,
                    "recency": 0.55, "popularity": 0.35 },
    "total": 8.42
  },
  "notes": [
    "$text must be the first stage of the pipeline — it cannot follow $addFields.",
    "$facet sub-pipelines do not use indexes; every branch scans what the first $match returned.",
    "Facet counts for multi-select filters exclude that filter's own selection (disjunctive counting).",
    "explain() ran because the panel is open. It is cached for 60s per pipeline shape."
  ],
  "explain_overhead_ms": 12
}
```

Rules: user input in the displayed pipeline is replaced with the placeholder `<q>` and the real value shown separately as escaped text; connection strings, database names, and hosts never appear; the panel reports its own overhead so it is never mistaken for query cost.

### 2.3 `GET /api/suggest`

```jsonc
{
  "seq": 17,
  "suggestions": [
    { "kind": "query",  "text": "react engineer", "weight": 412 },
    { "kind": "entity", "text": "Zenith Labs", "entity_type": "company", "id": "65a…" },
    { "kind": "skill",  "text": "react-native", "weight": 88 }
  ],
  "timing": { "total_ms": 9 }
}
```

`seq` echoes the client's sequence number. The client discards any response whose `seq` is lower than the last one applied — see §4.

### 2.4 Errors

Typed, rendered in place; the results region shows the error while the rest of the page keeps working.

```jsonc
{ "error": { "code": "rate_limited", "message": "Too many requests. Try again in a moment.",
             "retryable": true, "retry_after_ms": 4000 } }
```

Codes: `invalid_params` · `rate_limited` · `db_unavailable` · `timeout` · `internal`. A database timeout at 2 s returns partial results when any exist, flagged `meta.partial = true`, rather than failing the whole request.

---

## 3. Facet semantics

### 3.1 Combination rules

- **Within one facet:** OR. `sk=react,vue` matches either.
- **Across facets:** AND. `sk=react` plus `exp=senior` matches both.
- **Ranges:** inclusive both ends, AND with everything else.

Stated in the interface, because users otherwise assume AND everywhere and are confused when a selection makes the count grow.

### 3.2 Disjunctive counting in a single `$facet`

The detail most implementations get wrong. Select one skill and every other skill shows `0`, so a second skill can never be added.

The fix: a multi-select facet's own counts are computed against the query with **that facet's filter removed**. Single-select facets and ranges count against everything.

Mongo forces a specific shape here, because `$text` must be the first stage of the pipeline and therefore cannot be re-applied per branch. The resolution is to put text search and always-on filters in the first `$match`, then apply the *facet* filters inside each `$facet` branch:

```js
[
  // 1. Text and always-on filters only. This stage carries the index.
  { $match: { $text: { $search: q }, status: "open" } },

  // 2. Score once, before fan-out.
  { $addFields: { text_score: { $meta: "textScore" } } },
  { $addFields: { score: /* §5 */ } },

  // 3. One pass, many answers.
  { $facet: {
      results: [ { $match: ALL_FACET_FILTERS }, { $sort: { score: -1, _id: 1 } },
                 { $skip: (p - 1) * n }, { $limit: n }, { $project: RESULT_FIELDS } ],
      total:   [ { $match: ALL_FACET_FILTERS }, { $count: "n" } ],

      // Each multi-select facet omits its own filter — this is the disjunctive part.
      f_exp:   [ { $match: FILTERS_EXCEPT("exp") }, { $unwind: null },
                 { $group: { _id: "$experience_level", n: { $sum: 1 } } },
                 { $sort: { n: -1, _id: 1 } }, { $limit: 50 } ],
      f_sk:    [ { $match: FILTERS_EXCEPT("sk") }, { $unwind: "$skills" },
                 { $group: { _id: "$skills", n: { $sum: 1 } } },
                 { $sort: { n: -1, _id: 1 } }, { $limit: 50 } ]
  } }
]
```

Two costs, both documented in the panel:

1. **`$facet` sub-pipelines cannot use indexes.** Each branch scans the documents that survived stage 1, so stage 1 has to be selective. At ~5,000 jobs this is comfortable. At ten million it would not be, and the honest answer there is a dedicated engine.
2. **Array facets need `$unwind`**, which multiplies documents by array length before grouping. Skills arrays are capped at 12 per document in the seed for exactly this reason.

Counts are verified in tests against a brute-force reference implementation over random filter states. That test is the reason to trust the numbers.

### 3.3 Display rules

- Selected values pin to the top in selection order and stay put while counts update.
- Unselected values sort by count descending, then value ascending — deterministic, never reshuffling under the cursor.
- Zero-count values render disabled, not hidden.
- Facets over 8 values collapse with "Show all (N)"; over 20 also get an in-facet search box.
- Every facet header shows its own count of applied selections, so a collapsed facet never hides active state.

---

## 4. Suggestions

### 4.1 Why an anchored regex, and why it is fast

Mongo's text index does not do prefix matching — it indexes whole stemmed terms, so `$text` cannot answer "what starts with `rea`". Suggestions therefore come from a dedicated `suggestions` collection with a pre-folded field:

```js
// Indexed: { term_folded: 1, weight: -1 }
db.suggestions.find({ term_folded: { $regex: "^rea" } })
              .sort({ weight: -1 }).limit(10)
```

An **anchored, case-sensitive** regex on an indexed string field is answered by an index range scan. Adding `$options: "i"` makes it a full collection scan. That single detail is the difference between a 6 ms endpoint and a 300 ms one, so the field is folded at write time — lowercased and stripped of diacritics — and the query is folded identically before the regex is built. The panel calls this out, because it is the most transferable thing in the whole app.

Input is `re.escape`d before the anchor is applied, and capped at 64 characters.

### 4.2 Ordering and caps

Recent (max 3, empty-query only) → query completions (max 5) → entities (max 4) → skills (max 3), capped at 10 total. A longer list measurably slows selection.

### 4.3 Race handling

Three separate mechanisms, each closing a different failure:

| Mechanism | Closes |
| --- | --- |
| Debounce, 250 ms | A request per keystroke |
| `AbortController` | Wasted server work on superseded requests |
| Monotonic `seq`, compared on arrival | An older response overwriting a newer one |

The sequence guard is the only one that guarantees correctness. An aborted request may already have its response queued in the browser, so cancellation alone does not prevent flicker.

Composition events gate the whole path: no request fires between `compositionstart` and `compositionend`, so IME input is never suggested on a partial glyph. Minimum length for a remote call is 2 characters.

---

## 5. Relevance scoring

### 5.1 The formula

Computed inside the pipeline, weights supplied by a named profile:

```
score = w_text        × normalize(textScore)
      + w_title       × titleMatch          // 1.0 exact phrase, 0.6 all terms, 0.3 any term
      + w_skills      × (matchedSkills / queryTerms)
      + w_description × descriptionMatch
      + w_recency     × exp(-ln2 × ageDays / halfLifeDays)
      + w_popularity  × log1p(clicks) / log1p(maxClicks)
```

Additive rather than multiplicative, because each component is already normalized to roughly 0–1 and the panel has to display a breakdown that sums to the total. A breakdown that sums is a breakdown a reader can check.

Default profile:

| Component | Weight | Note |
| --- | --- | --- |
| `w_title` | 3.0 | Name or title match dominates, as users expect |
| `w_text` | 2.0 | Mongo's own `textScore`, normalized against the batch maximum |
| `w_skills` | 1.5 | Tag and skill overlap |
| `w_description` | 0.5 | Weakest signal, most abundant |
| `w_recency` | 1.0 | 30-day half-life for jobs; 90 for candidates; unused for companies |
| `w_popularity` | 0.8 | Log-damped click count |

### 5.2 Tie-breaking

Sort is always `{ score: -1, <secondary>: -1, _id: 1 }`. Ending on `_id` is not cosmetic: without a deterministic final key, equal-scored documents can swap between requests and results appear to jump around during pagination.

### 5.3 The Global tab

Raw scores from different collections are not comparable — `textScore` depends on each collection's term statistics. Sorting a merged list by raw score would systematically favor whichever collection has the shorter documents.

Global therefore runs each entity's pipeline, takes the top 20 from each, and merges by **reciprocal rank fusion**:

```
rrf(doc) = Σ over lists  1 / (k + rank(doc))        k = 60
```

Rank-based, so it is immune to score scale entirely. The panel shows each document's contributing ranks, which makes the mechanism legible rather than magic. This is a defensible answer, not a perfect one, and the PRD says so.

### 5.4 The fallback ladder

| Rung | Condition | Action | `meta.strategy` |
| --- | --- | --- | --- |
| 1 | Normal | `$text` with all filters | `text` |
| 2 | Zero hits | Retry with the single most restrictive filter dropped; offer it as one click | `text` |
| 3 | Still zero | Escaped, anchored prefix regex across the primary fields | `relaxed` |
| 4 | Still zero | Nearest term from the suggestions dictionary by edit distance over candidates sharing a first character; re-run with it | `suggested` |
| 5 | Still zero | Trending queries and an explanation of what was tried | — |

Did-you-mean comes from the dictionary rather than the index because Mongo has no fuzzy matching. The candidate set is bounded by the shared first character, so the edit-distance pass stays cheap.

---

## 6. Event schema

```jsonc
{
  "type": "search",              // search | suggest_shown | suggest_click | result_click
                                 // | zero_result | filter_apply | tab_switch | param_coerced
  "ts": "2026-09-02T10:14:22Z",
  "session_id": "s_9f2a…",       // client-generated, anonymous, rotates every 24h
  "q": "react engineer",
  "q_norm": "react engineer",    // folded — the grouping key for trending
  "tab": "jobs",
  "filters": { "exp": ["senior"], "sk": ["react"] },
  "result_id": "65f…",           // result_click only
  "position": 3,                 // result_click only, 1-based
  "total_hits": 284,
  "latency_ms": 41
}
```

Stored in `search_events` with a **90-day TTL index**. No IP addresses, no user agents, no personal data. Session ids are client-generated, anonymous, and rotate daily.

**Derived metrics:** trending queries (7-day window, zero-result queries excluded, minimum 2 characters, 5-minute cache) · zero-result queries ranked by frequency, which is the highest-value signal here · CTR by position · latency p50/p95.

---

## 7. Changelog

| Version | Date | Change |
| --- | --- | --- |
| v2 | 2026-09-02 | Retargeted to the SearchLab product definition: Mongo/FastAPI, Jobs/Companies/Candidates, short URL keys, explain payload, RRF for the global tab |
| v1 | 2026-09-02 | Initial contract |
