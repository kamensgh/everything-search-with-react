# Data Model — SearchLab

**Status:** Draft v1
**Scope:** collections, document shapes, index plan, seeding, reindexing.

Six collections. Three carry entities, one serves autocomplete, one records events, one holds configuration.

---

## 1. Collections

| Collection | Documents | Purpose |
| --- | --- | --- |
| `jobs` | ~5,000 | Job listings |
| `companies` | ~1,000 | Employers |
| `candidates` | ~2,000 | Public candidate profiles |
| `suggestions` | ~8,000 | Autocomplete dictionary, built from entity names, skills, and query logs |
| `search_events` | grows | Analytics, 90-day TTL |
| `config` | ~5 | Ranking profiles and facet definitions, so tuning is data |

---

## 2. Document shapes

Field names are stored as written. Every searchable string field has a folded twin (`*_folded`: lowercased, diacritics stripped) when it is used for prefix matching or exact filtering.

### 2.1 `jobs`

```jsonc
{
  "_id": ObjectId,
  "title": "Senior React Engineer",
  "title_folded": "senior react engineer",
  "description": "…",
  "company_id": ObjectId,
  "company_name": "Zenith Labs",          // denormalized for search and display
  "role_family": "frontend",              // frontend | backend | fullstack | mobile | data | devops | design | pm
  "skills": ["react", "typescript", "graphql"],   // folded at write, max 12
  "location": "remote",                   // folded slug
  "location_display": "Remote (GMT±3)",
  "work_mode": "remote",                  // remote | hybrid | onsite
  "experience_level": "senior",           // junior | mid | senior | lead
  "salary_min": 90000,
  "salary_max": 140000,
  "salary_currency": "USD",
  "status": "open",                       // open | closed — always-on filter
  "posted_at": ISODate,
  "click_count": 0,
  "indexed_at": ISODate
}
```

### 2.2 `companies`

```jsonc
{
  "_id": ObjectId,
  "name": "Zenith Labs",
  "name_folded": "zenith labs",
  "description": "…",
  "industry": "fintech",
  "size_band": "51-200",                  // 1-10 | 11-50 | 51-200 | 201-500 | 501-1000 | 1000+
  "employee_count": 138,
  "hq_location": "accra",
  "hq_location_display": "Accra, Ghana",
  "funding_stage": "series-a",            // bootstrapped | pre-seed | seed | series-a | series-b | series-c+ | public
  "founded_year": 2019,
  "tech_stack": ["python", "react", "postgres"],
  "open_jobs_count": 7,                   // maintained by the reindex step
  "click_count": 0,
  "indexed_at": ISODate
}
```

### 2.3 `candidates`

```jsonc
{
  "_id": ObjectId,
  "display_name": "A. Mensah",            // synthetic; no real people
  "display_name_folded": "a. mensah",
  "headline": "Backend engineer, Python and Go",
  "summary": "…",
  "skills": ["python", "go", "fastapi", "mongodb"],
  "years_experience": 6,
  "location": "nairobi",
  "location_display": "Nairobi, Kenya",
  "availability": "notice-30",            // immediate | notice-30 | notice-60 | not-looking
  "desired_role_family": "backend",
  "click_count": 0,
  "indexed_at": ISODate
}
```

### 2.4 `suggestions`

One collection serving all typeahead, so the endpoint is a single indexed lookup.

```jsonc
{
  "_id": ObjectId,
  "term": "React Engineer",
  "term_folded": "react engineer",        // lowercased, diacritics stripped — the indexed field
  "kind": "query",                        // query | job_title | company | skill | location
  "weight": 412,                          // query frequency, or entity popularity
  "entity_type": "job",                   // present for entity suggestions
  "entity_id": ObjectId,                  // present for entity suggestions
  "updated_at": ISODate
}
```

### 2.5 `search_events`

Shape in [SEARCH-SPEC §6](./SEARCH-SPEC.md#6-event-schema). No personal data, 90-day TTL.

### 2.6 `config`

```jsonc
{
  "_id": "ranking_profile:default",
  "weights": { "title": 3.0, "text": 2.0, "skills": 1.5, "description": 0.5,
               "recency": 1.0, "popularity": 0.8 },
  "half_life_days": { "jobs": 30, "candidates": 90 },
  "updated_at": ISODate
}
```

Ranking profiles live in the database so an experiment is a data change and the A/B toggle is a parameter, not a branch.

---

## 3. Index plan

### 3.1 Text indexes

**MongoDB permits exactly one text index per collection.** It may be compound across fields with per-field weights, and that single index has to serve every full-text query against the collection. This constraint shapes the whole design and is stated in the panel.

```js
db.jobs.createIndex(
  { title: "text", skills: "text", company_name: "text", description: "text" },
  { name: "jobs_text_idx",
    weights: { title: 10, skills: 5, company_name: 3, description: 1 },
    default_language: "english" }
);

db.companies.createIndex(
  { name: "text", description: "text", tech_stack: "text" },
  { name: "companies_text_idx", weights: { name: 10, tech_stack: 4, description: 1 } }
);

db.candidates.createIndex(
  { headline: "text", skills: "text", summary: "text" },
  { name: "candidates_text_idx", weights: { headline: 8, skills: 6, summary: 1 } }
);
```

Mongo's built-in weights feed `textScore`; the custom weights in [SEARCH-SPEC §5](./SEARCH-SPEC.md#5-relevance-scoring) sit on top of it. Both exist because Mongo's weights only affect term frequency scoring inside the text index, and cannot express recency or popularity at all.

### 3.2 Filter indexes

```js
// jobs
db.jobs.createIndex({ status: 1, experience_level: 1, work_mode: 1 }, { name: "jobs_filters_idx" });
db.jobs.createIndex({ skills: 1 },                                   { name: "jobs_skills_idx" });   // multikey
db.jobs.createIndex({ location: 1, status: 1 },                      { name: "jobs_location_idx" });
db.jobs.createIndex({ salary_min: 1, salary_max: 1 },                { name: "jobs_salary_idx" });
db.jobs.createIndex({ posted_at: -1 },                               { name: "jobs_recency_idx" });  // s=new
db.jobs.createIndex({ click_count: -1 },                             { name: "jobs_pop_idx" });      // s=pop

// companies
db.companies.createIndex({ industry: 1, size_band: 1, funding_stage: 1 }, { name: "companies_filters_idx" });
db.companies.createIndex({ hq_location: 1 },                              { name: "companies_hq_idx" });

// candidates
db.candidates.createIndex({ skills: 1 },                                     { name: "candidates_skills_idx" });
db.candidates.createIndex({ availability: 1, years_experience: 1 },          { name: "candidates_filters_idx" });
db.candidates.createIndex({ location: 1 },                                   { name: "candidates_location_idx" });

// suggestions — the one that makes typeahead fast
db.suggestions.createIndex({ term_folded: 1, weight: -1 }, { name: "suggestions_prefix_idx" });
db.suggestions.createIndex({ kind: 1, weight: -1 },        { name: "suggestions_kind_idx" });

// events
db.search_events.createIndex({ ts: 1 }, { name: "events_ttl_idx", expireAfterSeconds: 7776000 }); // 90d
db.search_events.createIndex({ type: 1, ts: -1 },   { name: "events_type_idx" });
db.search_events.createIndex({ q_norm: 1, ts: -1 }, { name: "events_query_idx" });
```

### 3.3 Index notes worth knowing

These are the facts that decide whether the app is fast, and each one appears in the panel:

1. **A text index and another index cannot both serve one query.** When `$text` is present it drives the query; the filter indexes then do not participate, and filtering happens on the documents `$text` returned. This is why the always-on `status` filter sits in the same `$match` and why the first stage must be selective.
2. **`$text` must be the first stage** of an aggregation pipeline. It cannot follow `$addFields` or appear inside a `$facet` branch. The whole pipeline shape in SEARCH-SPEC §3.2 follows from this one rule.
3. **An anchored regex uses an index; a case-insensitive one does not.** `{ $regex: "^rea" }` on `term_folded` is an index range scan. Adding `$options: "i"` turns it into a collection scan. Folding at write time is what makes the fast path available.
4. **`$facet` sub-pipelines never use indexes.** Everything after the first stage operates on the streamed documents.
5. **Multikey indexes on arrays** (`skills`) work for equality and `$in`, which is exactly what the facet filters need.
6. **Sorting by a computed field cannot use an index.** Relevance sort is always an in-memory sort over the matched set, which is bounded by the 100 MB aggregation memory limit — another reason stage one must be selective. `allowDiskUse` stays off deliberately: hitting that limit should be a visible failure, not a silent slowdown.

---

## 4. Seeding

`scripts/seed.py`, deterministic under a fixed seed, so fixtures and relevance baselines are reproducible.

**Volumes:** 1,000 companies → 5,000 jobs (jobs reference real companies) → 2,000 candidates.

**Realism.** Skills are drawn from a curated vocabulary of ~200 real technologies with a Zipf distribution, so `react` and `python` are common and `elixir` is rare — that skew is what makes facet counts and relevance interesting. Locations come from a fixed list weighted toward a few hubs. Salary bands correlate with experience level. Job titles are generated from role × seniority × modifier templates, not random strings.

**Injected pathologies**, deliberately, because clean data makes search work look trivial:

| Pathology | Rate | What it exercises |
| --- | --- | --- |
| Typos in titles | 8% | Zero-result ladder and did-you-mean |
| Near-duplicate listings | 5% | Ranking ties and the need for deterministic tie-breaks |
| Missing optional fields (salary, description) | 15% | Null-safe scoring and facet counting |
| Very short descriptions | 10% | Text score length normalization |
| Skewed click counts (Zipf) | all | Popularity boost with log damping |
| Accented names (Kwabena Osei-Bonsu, Zoë) | 6% | Diacritic folding on both index and query paths |

**Popularity seeding.** Click counts are pre-seeded from a Zipf distribution so the popularity signal has something to act on before any real traffic exists, and are then incremented by live clicks.

## 5. Reindexing

`scripts/reindex.py` is idempotent and safe to re-run:

1. Recompute folded fields (`*_folded`) for every document.
2. Rebuild the `suggestions` collection: entity names and titles, the skill vocabulary with document frequencies as weights, and the top query terms from `search_events` over the last 30 days (queries with at least 3 occurrences and at least one non-zero result).
3. Recompute `companies.open_jobs_count`.
4. Ensure every index in §3, reporting any that were missing.
5. Write `indexed_at`.

Suggestions get better as the app is used, which is the intended demonstration: the dictionary is built from behavior, not just from the corpus.

## 6. Data ethics

Candidate documents are entirely synthetic — generated names, generated headlines, no scraping, no real people. The seed script says so in a header comment, and the app says so on the Candidates tab. A search demo over real people's profiles would be a different project with different obligations.
