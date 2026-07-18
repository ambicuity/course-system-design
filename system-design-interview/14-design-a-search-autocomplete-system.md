# Design A Search Autocomplete System

## The Problem

You've been asked to design the dropdown that appears under a search box the instant a user starts typing — the one that turns `"cast ir"` into a ranked list like `cast iron skillet`, `cast iron dutch oven`, `cast iron grill press`. This looks like a toy feature. It isn't. Autocomplete sits on the critical path of the highest-frequency interaction in your product: every keystroke is a request, and every request carries a latency budget measured in tens of milliseconds. Get it wrong and users feel a stutter on every character they type, all day, across your entire user base.

The genuine difficulty is threefold. First, this is a **read-heavy, write-rarely** problem dressed up as a real-time system — the suggestions shown are usually built from data that's hours old, yet the read path has to feel instantaneous. Second, the naive approach (scan a table with a `LIKE 'prefix%'` filter) collapses at scale, because ranking "the best 5 completions of this prefix" is a different computational problem than "find rows matching this prefix," and doing both per keystroke under a tight SLA is what turns this into a systems problem rather than a database problem. Third, the corpus worth suggesting is a moving target — new products launch, a news event spikes a name that didn't exist last week, yesterday's popular query goes cold today. Optimize only for the steady state and you feel stale; optimize only for freshness and you blow the latency budget.

Interviewers use this problem because it forces you to reason explicitly about the boundary between an **offline pipeline** (aggregate, rank, build an index) and an **online serving path** (accept a prefix, return ranked suggestions in single-digit milliseconds), and to justify the freshness/latency/cost triangle rather than hand-wave it. The same architecture, with different knobs, recurs in web search, e-commerce search bars, IDE symbol completion, and map/address lookup.

## Requirements and Scope

**Functional requirements**

- Return the top *k* (we'll use k = 5) ranked query suggestions for whatever prefix the user has typed so far, updated after every keystroke.
- Rank by historical popularity, with some weight toward recent trends over all-time frequency.
- Work for prefixes as short as one character and as long as a full phrase.
- Support English plus a handful of other scripts (Latin-alphabet languages, with one CJK language as a stretch case below).
- Surface newly-popular queries within a bounded, known delay.

**Non-functional requirements, with concrete targets**

- **Latency:** p99 end-to-end under 100 ms; server-side p99 under 20 ms.
- **Availability:** 99.9% for the suggestion path. A failed or slow call must degrade to "no suggestions," never to a broken search box.
- **Scale (our worked example):** 40 million distinct users search per day, averaging 3 completed searches per session, each typed at ~18 characters before the user clicks a suggestion or hits enter.
- **Consistency:** eventually consistent between "what's popular right now" and "what's suggested" — bounded staleness, not real-time correctness.
- **Storage growth:** raw logs may grow forever; the *serving* index must not — rarely repeated queries age out.

**Scoping questions worth asking up front**

- Suggesting past *search queries*, or *catalog entities* (products, places) — different pipelines.
- Personalized per user/session, or one global ranking?
- Exact prefix match only, or fuzzy/typo-tolerant too?
- What staleness window is acceptable for a trending query to appear?
- Single language/region first, or multi-language from day one?
- Reuse an existing search backend (Elasticsearch), or design the full stack?

## Back-of-the-Envelope

**Query volume and QPS.** 40M users × 3 searches/session = 120M completed searches/day. At ~18 characters typed per search, firing one request per keystroke but cutting a third of those via client-side debouncing gives ~12 requests per completed search → 120M × 12 ≈ 1.44 billion autocomplete requests/day. Average QPS = 1.44B / 86,400s ≈ **16,700 QPS**. With a 4x peak-to-average ratio for the busiest region, peak ≈ **67,000 QPS**.

That single number — 67K QPS at peak, each needing a sub-20ms response — rules out a general-purpose relational database as the serving layer. This has to come out of memory.

**Raw log storage.** Each logged query event ≈ 100 bytes (user id, text, timestamp, locale, flags). 120M events/day × 100 bytes ≈ 12 GB/day. Retained 60 days for trend analysis → **~720 GB**, cheap on object storage and never touched by the serving path.

**Serving index size — worked example.** Suppose aggregation keeps the top 5 million distinct queries worth suggesting (a long-tail cutoff — single-user, single-occurrence queries aren't indexed), averaging 20 characters each.

- A trie shares prefixes, so node count is well below `5M × 20`. English query corpora show heavy sharing in the first 4–6 characters; a common rule of thumb is ~3–4x the distinct-query count rather than 20x. At 4x: 5,000,000 × 4 ≈ **20 million nodes**.
- Per node: 1 byte character + ~40 bytes child-pointer map + a cached top-5 list (5 × 12 bytes for id+score = 60 bytes) ≈ **~100 bytes/node**.
- Total ≈ 20,000,000 × 100 bytes = **2 GB**.

A 2 GB structure fits comfortably in RAM on one box, with room to spare replicated across a small fleet. That's the whole argument for keeping the serving structure in memory: after aggregation and long-tail trimming, the distinct-suggestable-entity count is orders of magnitude smaller than raw event volume.

**Bandwidth.** Each response ≈ 5 suggestions × ~30 bytes text + metadata ≈ 300 bytes, ~600 bytes on the wire with overhead. At 67,000 QPS × 600 bytes ≈ **~40 MB/s** at peak — trivial; latency and memory locality are the real constraints, not bandwidth.

**Prefix cache memory.** A cache of the 500,000 hottest prefixes at ~600 bytes/response ≈ **300 MB** — small, and it's what absorbs the power-law-skewed request pattern where a handful of short prefixes dominate volume.

## High-Level Architecture

Two mostly-decoupled halves: an **offline pipeline** turning raw logs into a servable ranked index, and an **online serving path** answering prefix requests out of memory.

```mermaid
flowchart LR
    U["User's browser"] -->|"debounced keystroke"| CDN["Edge / CDN cache"]
    CDN --> GW["API gateway"]
    GW --> SS["Suggestion service"]
    SS --> RC["Redis prefix cache"]
    SS --> TR["Sharded trie servers"]
    TR --> IDX["Index store (versioned snapshots)"]

    L["Search query logs"] --> KS["Log stream / Kafka"]
    KS --> AG["Batch aggregation job"]
    AG --> RANK["Ranking + top-k builder"]
    RANK --> IDX
    IDX -->|"publish new version"| TR
```

1. Every completed search is logged as an event into a durable stream (Kafka or equivalent) — never written synchronously into anything the serving path touches.
2. An hourly **batch aggregation job** counts query frequency over a rolling window, filters noise and PII, and blends with historical weighted frequency.
3. A **ranking + top-k builder** computes the ranked completion list for every servable prefix and writes it as a new **versioned index snapshot**.
4. The snapshot publishes to sharded **trie servers**, which swap in the new version atomically — the old version keeps serving until the new one is fully warm.
5. On read, a keystroke goes browser → CDN edge → API gateway → **suggestion service**, which checks a **Redis prefix cache** first, then falls through to the correct **shard** of the in-memory trie fleet.
6. The response requires zero on-the-fly ranking — all expensive work happened offline; online, it's traversal and cache lookups only.

The core decision: **push all ranking to the offline pipeline; make the online path a nearly stateless, precomputed lookup.** Every deep dive below elaborates on keeping that lookup fast, fresh, and cheap.

## Deep Dives

### Prefix suggestions, top-k, and the latency budget

Given prefix `p`, return the top `k` historically-popular completions in single-digit milliseconds at 60K+ QPS. Two structural choices dominate.

**Trie with precomputed top-k per node.** Build a character trie over the distinct query corpus. Offline, at every node, precompute and cache the top-k completions reachable beneath it. Online, walk the trie character by character and return the final node's cached list — no ranking, no subtree scan, O(prefix length).

```mermaid
flowchart TD
    R["root"] --> C["'c'"]
    C --> CA["'ca'"]
    CA --> CAS["'cas'"]
    CAS --> CAST["'cast'"]
    CAST -->|"top-3 cached here"| L1["cast iron skillet (9,120)"]
    CAST --> L2["cast iron dutch oven (6,410)"]
    CAST --> L3["casting call nyc (2,003)"]
```

A ranking change at one leaf can ripple through every ancestor's cached list, which is why this is a full offline rebuild-and-swap rather than an incremental in-place patch — patching a live trie node by node on every score change is fiddly and buys nothing once you accept minutes-to-hours freshness.

**Flattened prefix-to-suggestions table.** Instead of a tree, precompute a flat key → top-k map (key = prefix string) in Redis, RocksDB, or a sharded hash map. Lookup is O(1) instead of O(length).

The trade-off is memory versus simplicity. A trie shares prefix storage across queries; a flat table needs one entry *per prefix length of every distinct query* (`"c"`, `"ca"`, `"cas"`, ... all separate keys), inflating storage roughly by average query length. For our 5-million-query, 20-character-average corpus, that's up to 100 million flat keys versus ~20 million trie nodes — roughly a 5x blow-up in the worst case. The upside: it's just a key-value store, easy to shard and hand to an infra team that already runs Redis, versus a bespoke trie fleet someone has to build and operate. Many production systems accept the extra memory for that operational simplicity.

### The offline data pipeline

The offline side has three jobs: turn raw events into trustworthy frequency counts, filter down to a safe servable corpus, and publish new index versions without ever taking serving down.

```mermaid
sequenceDiagram
    participant L as Query log stream
    participant W as Windowed aggregator
    participant F as Filter and safety pass
    participant Rk as Ranker
    participant Pb as Index publisher
    participant Sv as Trie shard fleet

    L->>W: raw query events, rolling 1h window
    W->>F: query text, count pairs
    F->>F: drop PII, profanity, one-off noise
    F->>Rk: cleaned frequency table
    Rk->>Rk: blend with decayed historical scores
    Rk->>Pb: new ranked index snapshot, versioned
    Pb->>Sv: push snapshot v(n+1), warm in background
    Sv->>Sv: atomic swap v(n) to v(n+1)
```

- **Aggregation window.** Hourly tumbling windows, blended with a decayed combination of prior windows so recent hours weigh more — this avoids both "flat all week" and "one noisy hour dominates."
- **Filtering is not optional.** Query logs carry single-occurrence noise, PII, and abusive strings. A minimum-*distinct-user* threshold (not just minimum count) prevents one person's repeated searches from leaking into everyone's suggestions.
- **Blend, don't replace.** Pure "rank by this hour" is unstable and gameable; blend a decayed long-run score with a short-term recency boost.
- **Publish as immutable, versioned snapshots.** Build fully, warm it, sanity-check it (e.g., total suggestion count didn't drop 90% versus last version), then atomically swap the pointer live traffic reads from. Never mutate the live structure in place.

### Serving: sharding, caching, and the client

**Sharding by prefix.** Shard by the first one or two characters (`"a*"` on group A, and so on), splitting hot first-letters further by second character. This keeps routing O(1) — computable from the prefix itself, no lookup service — and keeps each shard's trie small.

```mermaid
flowchart LR
    Req["Incoming prefix request"] --> Router{"First 1-2 chars"}
    Router -->|"a-e"| S1["Shard group 1"]
    Router -->|"f-m"| S2["Shard group 2"]
    Router -->|"n-s, hot, split further"| S3["Shard group 3"]
    Router -->|"t-z"| S4["Shard group 4"]
```

**Multi-layer caching.** Prefix traffic follows a power law — a handful of short, common prefixes dominate volume, which makes caching unusually effective:

- **Redis prefix cache** in front of the trie shards absorbs hot prefixes without a trie traversal.
- **CDN/edge caching** for near-universal short prefixes shaves a network round trip.
- **Browser-side caching** keyed by prefix, plus debouncing (skip firing for keystrokes under ~100–150ms apart), cuts requests before they leave the client — the cheapest latency win in the system and easy to forget in an interview.

**Graceful degradation.** A slow or down shard should time out fast (e.g., 15ms) and return an empty list rather than block search submission. Autocomplete is a progressive enhancement, never a dependency.

### Freshness, trending queries, typo tolerance, and personalization

**Freshness** is a window-size and blend-weight problem: a two-tier scheme — a slow-moving base score (rebuilt every few hours from a long window) plus a fast-moving trending signal (recomputed every few minutes from a short window) — gives both reliability and recency without rebuilding a multi-gigabyte index constantly.

*Worked example:* base score = decayed 30-day frequency; trending score = last-15-minutes count normalized against that query's own historical baseline (so a query with zero history spiking to 500 hits stands out far more than one that always sees 500 hits/hour). Final score = `0.8 × base + 0.2 × trending`, with the trending term recomputed every 5 minutes. A breaking-news query can surface within roughly 5–20 minutes of spiking, while the bulk of the index stays cheap on an hourly cycle.

**Typo tolerance** is a genuinely separate structure, often conflated with prefix completion. Exact-prefix tries don't tolerate a missing or transposed character. Two fixes: (a) precompute misspelling → canonical mappings from query-log correction patterns, or (b) fall back to bounded edit-distance search (BK-tree, Levenshtein automaton) only after an exact-prefix lookup returns little — fuzzy search is meaningfully more expensive and doesn't need to run on every keystroke.

**Personalization** is a scope decision. A fully global ranking is far cheaper to build and serve than per-user ranking, which multiplies index size by segment count. A common middle ground: serve the global top-k, then splice in a small number of the user's own recent matching queries at the top.

### Multi-language considerations

Character-level tries assume a small, fixed alphabet — fine for English, strained for large character sets (CJK) or transliterated input (Pinyin → Hanzi), where what's typed isn't the script that should be suggested. The fix is tokenizing at the granularity appropriate to the language, with input-method transliteration as a distinct upstream step feeding the same ranking machinery. Normalization is also locale-specific: case folding, diacritic handling, and word segmentation differ by language — Chinese and Japanese have no whitespace boundaries at all, so "prefix" itself needs redefinition. The architecture stays the same (offline aggregation, precomputed top-k, sharded in-memory serving); each script may just need its own tokenization stage feeding a shared serving fleet. Naively treating accent-insensitive matching as universal is a reliable source of bugs where the accent is phonemically meaningful, not decorative.

## Trade-offs

| Approach | Read latency | Build complexity | Memory cost | Freshness | Ops burden |
|---|---|---|---|---|---|
| Trie, precomputed top-k per node | Fastest (O(prefix length)) | Higher — custom serialization, sharding, warm-swap | Lower (shared prefix nodes) | Full rebuild to reflect new rankings | Higher — bespoke service |
| Flattened prefix→suggestions table (Redis/KV) | Fast (O(1) hash lookup) | Lower — standard KV tooling | Higher (3–5x trie's footprint typically) | Same cadence; individual keys easier to patch | Lower — reuse existing infra |
| Live query against a search index (Elasticsearch prefix query) | Slower (tens of ms, real ranking per request) | Lowest — reuse existing cluster | Depends on cluster; higher per-query CPU | Can be closer to real-time | Medium — risk of contention with primary search |
| Naive DB `LIKE 'prefix%'` | Slowest, degrades further under load | Lowest initially | Low, scales poorly | Real-time in principle | Deceptively low until it falls over |

The trie and flattened-table approaches converge on the same idea — offline ranking, near-O(1) online lookup — and differ mainly on memory versus engineering effort. Default to the flat table unless memory at your scale is a measured problem, not a hypothetical one. Reusing an existing search cluster for autocomplete is tempting but conflates two different latency/cost profiles under one workload; per-keystroke autocomplete traffic competing with revenue-critical search traffic is a classic self-inflicted incident.

## Failure Modes and Pitfalls

- **Treating this as a database-lookup problem.** Proposing `SELECT ... WHERE query LIKE 'prefix%' ORDER BY frequency LIMIT 5` against a live table is correct in spirit and wrong in execution — nothing makes ranked prefix match on a growing table cheap at tens of thousands of QPS with single-digit latency.
- **Recomputing rankings on the read path.** Any nontrivial sorting or scoring at request time reintroduces the exact cost the offline/online split exists to remove.
- **Forgetting cold-start shards.** A freshly deployed or rebuilt shard needs to warm before it can serve at target latency; routing traffic to a cold replica produces a visible spike right after every deploy.
- **Leaking private data into suggestions.** Query logs contain typos and personally identifying strings. Suggesting one user's rare or sensitive query to another user is a real privacy incident — minimum-distinct-user thresholds and PII filtering are core requirements, not hardening.
- **No graceful degradation.** A blocking suggestion call turns an enhancement into a single point of failure for the product's primary interaction.
- **Ignoring the power-law shape of prefix traffic.** Uniformly-sized shards and caches will be dominated by a handful of very short, very common prefixes unless you deliberately split hot shards further.
- **Overbuilding personalization or typo tolerance first.** Both are valuable layered enhancements, not substitutes for a working global-ranking pipeline — designing all of it simultaneously is a common way to run out of interview time before covering the core architecture.
- **Assuming one aggregation window fits all products.** A 24-hour batch window is fine for catalog autocomplete; far too slow for a news-adjacent product where "trending right now" is the point.

## Real-World Systems

Large web search engines have long treated query suggestion as one of the most latency-sensitive surfaces in the entire product; it's well known publicly that this class of feature relies on precomputed, in-memory serving structures built from aggregated query logs rather than live database querying — "aggregate offline, serve from memory, refresh on a bounded cycle" is an industry-standard pattern, not any one company's secret.

E-commerce search bars typically suggest a blend of past queries *and* catalog entities (product titles, brand names), because a large share of valuable completions are things nobody has searched for yet — a brand-new product has zero query history but should be suggestable the moment it's indexed. That's why these pipelines usually fold catalog updates into the same offline process as log aggregation rather than relying on query frequency alone.

Code editors solve a structurally identical problem for symbol completion: rank completions for a partial identifier under a sub-frame-time budget. The data source is completely different (static code analysis instead of query logs), but the serving shape — precomputed structure, in-memory lookup, zero live ranking per keystroke — is the same pattern on a different corpus.

Mapping and navigation products add a twist: popularity alone is a poor signal, because location and travel context matter enormously — "starbucks" typed in Seattle should rank differently than the same prefix typed in Tokyo. This is a well-known public example of blending geographic context into the same base architecture rather than building a different system.

## Interview Q&A

**Q: Why precompute top-k at every trie node instead of computing it at request time?**
Computing "best k under this node" per request means touching the whole subtree on every keystroke — the O(subtree size) cost the design exists to avoid. Precomputing once, offline, turns every read into an O(prefix length) traversal with no ranking work.

**Q: A query spikes due to breaking news — how do you surface it faster than your hourly rebuild?**
Run a second, short-window trending signal (e.g., every 5 minutes) blended into the base ranking, rather than shrinking or rushing the full rebuild. The base index stays cheap and infrequent; only the trending overlay needs to move fast.

**Q: What happens if an index rebuild gets stuck?**
Keep serving the last known-good version — that's strictly better than serving nothing or blocking. Treat a missed rebuild as a monitored, alertable condition, not a reason to propagate failure to users.

**Q: How do you shard, and what happens when one shard gets disproportionately hot?**
Shard by prefix (first one or two characters) so routing needs no lookup step; split a hot shard further by the next character, and lean harder on caching in front of it so steady-state load is dominated by cache hits.

**Q: Would you personalize suggestions? What does it cost?**
Only as a layer on a shared global ranking — full per-user indexes multiply storage and build cost by user count. Cheaper: splice a user's own recent matching queries into the top of the global list at serving time.

**Q: How do you keep private queries out of suggestions shown to other users?**
Filter during offline aggregation using a minimum-*distinct-user* threshold rather than minimum count, plus explicit PII pattern filtering, so no query reaches the shared corpus until enough independent people have typed it.

**Q: Why not just reuse Elasticsearch, since you probably already run it for full search?**
You can at lower QPS, but a prefix query does real per-request ranking work and competes for the same cluster as your primary search traffic; since autocomplete fires per keystroke it's inherently higher-volume, so at scale that contention becomes a real operational risk — hence a dedicated precomputed serving path.

**Q: How do you validate a new index version before it goes live?**
Compare aggregate stats against the previous version — total suggestion count, score distribution, spot-checked known-popular prefixes — and gate the atomic swap on those checks passing, catching pipeline bugs before users see them.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Trie | Just a tree that stores strings | A tree where each edge is one character and each root-to-node path is a prefix, sharing storage across strings with common prefixes |
| Top-k | The final list shown to any user | The k highest-ranked items for a given key, per a ranking function — k and the ranking criteria are design choices, not fixed constants |
| Prefix cache | The same thing as the trie itself | A separate key-value cache (e.g., Redis) in front of the index, storing precomputed responses for hot prefixes to skip even a fast trie traversal |
| Debouncing | A server-side rate limit | A client-side delay before firing a request until typing pauses briefly, reducing request volume with no server involvement |
| Query log aggregation | Just counting how often a query appears | Windowing, deduplicating by distinct user, filtering unsafe entries, and blending recent with historical frequency into one trustworthy signal |
| Index snapshot / version | A live, continuously mutated structure | An immutable structure from one offline pipeline run; new versions build in full and swap in atomically, never patched in place |
| Sharding by prefix | The same as sharding by hash of the full query | Splitting the fleet by the first characters of the prefix specifically, so routing needs no lookup and load follows language's natural skew |
| Typo tolerance | The same feature as prefix completion, just fuzzier | A structurally distinct edit-distance or mapping-based capability, layered as a fallback after exact-prefix lookup, not a modification of it |
| Freshness window | How fast the UI redraws after a rebuild | The bounded, known delay between a real popularity change and it being reflected in serving — a deliberate parameter, not incidental |
| Trending signal | The primary ranking mechanism | A secondary, short-window, fast-refreshing score blended with a slower baseline, meant to surface spikes without rebuilding the whole index |

## Further Reading

- [Redis documentation — Sorted Sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/) — the data structure most flattened-table and trending-score implementations lean on for ranked lookups.
- [Elasticsearch Completion Suggester documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-suggesters.html) — a production-grade prefix-suggestion engine built on a finite state transducer, useful for comparing against a bespoke trie service.
- [Apache Lucene](https://lucene.apache.org/core/) — the FST-based library underlying Elasticsearch's completion suggester; worth studying as a memory-efficient alternative to a plain trie.
- [Apache Kafka documentation — log compaction](https://kafka.apache.org/documentation/#compaction) — background on structuring a durable, cost-effective query-log stream.
- [Trie — Wikipedia](https://en.wikipedia.org/wiki/Trie) — solid reference on the core structure, including radix tree and ternary search tree variants worth comparing.
- [BK-tree — Wikipedia](https://en.wikipedia.org/wiki/BK-tree) — the classic structure for bounded edit-distance search, relevant to the typo-tolerance deep dive.
