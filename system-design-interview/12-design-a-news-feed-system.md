# Design A News Feed System

## The Problem

You're asked to design the home feed for a social product: the scrolling list of posts a user sees when they open the app. Someone you follow posts a photo, and within a second or two it should show up when your friends open their feed. Simple to say, surprisingly nasty to build at scale, because a news feed sits at the intersection of two workloads that want opposite things.

On one side you have writes: a single post from one author. On the other side you have reads: potentially millions of people whose feeds now need to reflect that post, each shaped by a *different* social graph, ranking preference, and set of already-seen items. The naive relational answer — `SELECT * FROM posts WHERE author_id IN (SELECT followee_id FROM follows WHERE follower_id = ?) ORDER BY created_at DESC` — works fine in a demo and falls over once a single account has ten million followers and query volume hits tens of thousands per second. You can't run that join, at that fan-out, at that latency budget, no matter how many indexes you add.

The genuinely hard part isn't storing posts — that's solved. It's deciding *when* to do the expensive work of matching posts to viewers: at write time, at read time, or some blend of the two — then living with the consequences under real traffic skew, where a tiny fraction of accounts produce a huge fraction of the read load. Everything else here — caching, ranking, pagination, deletes — is downstream of that one decision.

## Requirements and Scope

**Functional requirements**

- A user can publish a post (text, optionally media attachments) to their followers.
- A user can view their home feed: a paginated, reverse-chronological or ranked list of posts from accounts they follow.
- A user can follow / unfollow another account; the feed reflects that change on the next load.
- A user can like, comment on, or delete their own post, with the feed reflecting edits and deletions promptly.
- The system supports infinite scroll (cursor-based pagination), not fixed pages.

**Explicitly out of scope** (call this out loud in an interview): the "Explore"/"For You" discovery feed built from content you *don't* follow, direct messages, notification delivery, and search — different systems with different consistency and ranking needs, even sharing infrastructure like the post store.

**Non-functional requirements, with concrete targets**

- **Scale**: ~85 million daily active users (DAU), ~260 million monthly active users, average follower count ~180, with a long tail of accounts having 5–20 million followers.
- **Latency**: p99 feed-read latency under 250 ms; publish acknowledgment under 500 ms — the post need not be visible to every follower instantly, but the author needs fast confirmation.
- **Availability**: 99.95% for reads — a slow or partially stale feed is an acceptable degradation; an app that fails to open is not.
- **Consistency**: eventual consistency is fine for how quickly a post appears in a *follower's* feed (seconds); the *author's own* view should be strongly consistent, ideally read back from write-path state rather than waiting for fan-out.
- **Durability**: posts, once acknowledged, must not be lost — durable storage with replication, independent of the feed cache.

**Scoping questions worth asking out loud before you design anything**

1. Reverse-chronological only, or does ranking/scoring need to be supported from day one?
2. Is there a maximum follower count we need to special-case, or is the graph roughly uniform?
3. Do posts support edits, or only creation and deletion?
4. Is there a "mark as read" concept, or does every app open re-render from the top?
5. Single region or multi-region with users who follow across regions?
6. Do we need to support private accounts / blocked users, which change the fan-out audience per post?

## Back-of-the-Envelope

**Worked example: request rates.**

- DAU: 85,000,000. Assume each active user opens the app and loads the home feed an average of 8 times per day (cold opens plus pull-to-refresh).
- Daily feed reads = 85,000,000 × 8 = 680,000,000 reads/day → average read QPS ≈ 680,000,000 / 86,400 s ≈ 7,870 QPS.
- Traffic isn't flat — assume a 4× peak-to-average ratio for evening hours. Peak read QPS ≈ 31,500 QPS.

- Assume 12% of DAU publish at least one post per day, averaging 1.3 posts per publishing user: 85,000,000 × 0.12 × 1.3 ≈ 13,260,000 posts/day.
- Average write QPS ≈ 13,260,000 / 86,400 ≈ 153 QPS. Even at a generous 6× peak multiplier for posting spikes, that's under 1,000 QPS.

The takeaway from this arithmetic, and it's the single most important observation in this whole lesson: **reads outnumber writes by roughly 50 to 1.** Any architecture that makes reads cheap at the cost of making writes more expensive is very likely a good trade here — which is exactly the logic behind fan-out-on-write, covered below.

**Worked example: post storage.**

- Average post row (text + metadata: author id, timestamp, visibility flag, counters) ≈ 300 bytes; average media reference (a pointer to blob storage, not the media itself) ≈ 150 bytes, present on ~35% of posts. Per-post storage ≈ 300 + (0.35 × 150) ≈ 353 bytes.
- Daily metadata volume ≈ 13,260,000 × 353 bytes ≈ 4.68 GB/day → annual ≈ 1.7 TB/year before replication, ≈ 5.1 TB/year at 3× replication. Comfortably shardable across a handful of database nodes.

Media itself is a different story: assume 35% of daily posts carry media, averaging 2.5 MB per original upload (before the CDN generates thumbnails and resized variants). Daily raw media ingest ≈ 13,260,000 × 0.35 × 2.5 MB ≈ 11.6 TB/day — the number that tells you media must live in object storage behind a CDN, never in your primary relational or key-value store.

**Worked example: feed cache memory** — see the Feed Cache Design deep dive below; it depends on decisions we haven't made yet (how many post IDs to cache per user), so it's worth walking through after fan-out is settled.

## High-Level Architecture

A concrete request flow ties the pieces together: a publish enters through the API tier, gets durably stored, and then triggers asynchronous fan-out; a read hits a cache of pre-computed IDs and hydrates them into full posts.

```mermaid
flowchart LR
    U["Author client"] -->|"POST /posts"| GW["API gateway"]
    GW --> PUB["Publish service"]
    PUB --> PSTORE["Post store (sharded DB)"]
    PUB --> MEDIA["Media upload + CDN"]
    PUB -->|"enqueue"| Q["Fan-out queue"]
    Q --> FO["Fan-out workers"]
    FO --> GRAPH["Social graph service"]
    FO --> CACHE["Feed cache (per-user ID lists)"]

    R["Reader client"] -->|"GET /feed"| GW
    GW --> FEED["Feed service"]
    FEED --> CACHE
    FEED --> RANK["Ranking service"]
    FEED --> HYD["Hydration: post store + media"]
    HYD --> R
```

**Components and data flow:**

- **API gateway** terminates TLS, does auth, and applies per-user rate limiting so a single abusive client can't hammer the fan-out path.
- **Publish service** validates the post, writes it durably to the **post store** first, kicks off media upload plus CDN invalidation, then enqueues an async fan-out job. Acknowledging the author after the durable write but before fan-out completes is what gives fast publish latency without sacrificing durability.
- **Fan-out queue and workers** consume jobs, look up the author's followers from the **social graph service**, and push the new post ID into each follower's entry in the **feed cache** — the write-amplification step, discussed below.
- **Feed cache** stores, per user, a bounded list of recent post IDs (not full bodies). This is what makes reads cheap: a lookup plus batch hydration, not a graph traversal.
- **Feed service** on the read path pulls the ID list from cache, asks the **ranking service** to score or re-order it (or skips this for pure reverse-chron), then **hydrates** into full post content and returns a page.
- **Social graph service** owns follow/unfollow edges and answers "who follows author X," backed by its own store optimized for adjacency queries, separate from the post store.

## Deep Dives

### Publish and read APIs

Keep the API surface boring — the interesting engineering is elsewhere.

```
POST /v1/posts
  body: { text, media_ids[], visibility }
  returns: { post_id, created_at, status: "accepted" }

GET /v1/feed?cursor=<opaque_token>&limit=20
  returns: { posts: [...], next_cursor: <opaque_token> }
```

Two details matter more than they look:

1. **`status: "accepted"` instead of `"published"`.** The client should treat the response as "durably stored, fan-out in progress," not "visible to everyone right now." If the author-side UI needs to show the post immediately, serve it from a fast path that reads the author's own recent posts directly, rather than waiting on their own fan-out job.
2. **Cursor, never offset.** `GET /feed?page=4&limit=20` breaks the moment new posts get inserted ahead of page 4 — you'll skip or duplicate items. An opaque cursor (an encoded timestamp + post ID, or a position in the cached ID list) stays stable under concurrent inserts. More in the pagination section below.

### Fan-out-on-write vs. fan-out-on-read, and the hybrid answer for high-follower accounts

This is the crux of the whole design. There are two honest strategies and one pragmatic blend.

**Fan-out-on-write (push):** when a post is created, the async workers above immediately write the post ID into every follower's feed cache. A read is then just "look up my cache entry" — O(1), regardless of how many people the reader follows.

**Fan-out-on-read (pull):** do nothing at write time beyond storing the post. When a user opens their feed, fetch recent posts from every account they follow, merge, sort, and return — O(1) write, but O(followee count) read, fanning in across potentially hundreds of shards.

A sequence diagram makes the write-time cost of the push model explicit — one publish becomes many cache writes.

```mermaid
sequenceDiagram
    participant A as Author
    participant P as Publish service
    participant G as Graph service
    participant W as Fan-out worker
    participant C as Feed cache

    A->>P: New post
    P->>P: Persist to post store
    P-->>A: 202 accepted
    P->>W: Enqueue fan-out job
    W->>G: Get followers of author
    G-->>W: Follower ID list
    loop for each follower shard
        W->>C: Append post ID to follower feed
    end
```

**Worked example: cost comparison.** Take a typical author with 180 followers, and recall roughly 13.26 million posts/day.

- *Push cost*: each post triggers one cache write per follower. Total ≈ 13,260,000 × 180 ≈ 2.39 billion writes/day, or ≈ 27,600 writes/sec average — a lot, but they're cheap, single-key appends that a store like Redis handles at high throughput per node, easily sharded by follower ID.
- *Pull cost*: each of the 680 million daily feed reads has to fan out across ~180 followees and merge results: 680,000,000 × 180 ≈ 122.4 billion followee-lookups/day — roughly 50× more total lookup work than the push model's writes, and critically, *on the critical path of every read*, where our latency budget is 250 ms p99.

This is why fan-out-on-write wins the common case: it trades a large volume of cheap, async, off-critical-path writes for a small volume of expensive, on-critical-path reads — and reads already outnumber writes 50 to 1.

**But push breaks down at the tail.** Consider an account with 20 million followers. A single post now means 20 million cache writes — at 5,000 writes/sec per worker shard, over an hour to fully propagate, during which some followers see it and others don't. Pure push doesn't scale to power-law follower distributions, which every real social graph has.

**The hybrid answer**, used in some form by essentially every large feed system: classify accounts by follower count. Ordinary accounts (below some threshold, say 50,000 followers) use fan-out-on-write. High-follower accounts skip fan-out entirely; every reader's feed assembly instead does a lightweight pull just for the small set of high-follower accounts they follow, merging that with cached pushed content. Since almost nobody follows more than a handful of mega-accounts, this pull is cheap per-request even though it happens on the read path.

```mermaid
flowchart TD
    P["New post from author"] --> CHECK{"Follower count > threshold?"}
    CHECK -->|"No: normal account"| PUSH["Fan-out-on-write to follower caches"]
    CHECK -->|"Yes: celebrity account"| SKIP["Skip fan-out, store post only"]
    READ["Feed read request"] --> MERGE["Merge cached pushed IDs"]
    SKIP -.->|"pulled at read time"| MERGE
    MERGE --> RESULT["Final ordered feed"]
```

### Feed cache design and post storage

The feed cache should store **post IDs and a small amount of ranking metadata, not full post bodies.** This matters enormously for memory footprint and for staying correct when a post is edited or deleted — you never want a stale full copy of content sitting in thousands of per-user caches.

A practical structure per user: a capped, ordered list (Redis sorted set or equivalent) of the most recent N post IDs, scored by timestamp or ranking score, capped at some depth like 1,000 entries — deep enough to cover many pagination sessions without falling back to a cold path.

```
ZADD feed:{user_id} {score} {post_id}
ZREMRANGEBYRANK feed:{user_id} 0 -1001   -- trim to cap
```

**Worked example: feed cache memory.** Suppose we cache 800 post-ID entries per active user (enough for roughly 40 pages of 20 posts), and each sorted-set entry costs about 24 bytes (8-byte post ID/score plus the structure's per-entry overhead).

- Per user: 800 × 24 bytes ≈ 19.2 KB.
- Across 85 million DAU: 85,000,000 × 19.2 KB ≈ 1.63 TB.
- At roughly 24 GB of usable memory per cache node, that's about 68 nodes, comfortably shardable by user ID hash — a tractable number for an in-memory tier. Caching full post bodies instead (5–10× larger per entry once you include text and media metadata) would push this into the tens of terabytes for no latency benefit, since hydration is fast when it's a batched multi-get by ID.

**Post storage** stays a separate, durable, sharded store holding the actual content — text, author reference, timestamp, visibility flag, and a *reference* to media (an object storage key or CDN URL), never the media bytes themselves. Media lives in blob storage behind a CDN with its own lifecycle, decoupled from the post metadata store. Hydration on the read path is a batched lookup across post IDs pulled from the cache — one round trip, not one query per post.

### Ranking vs. reverse-chronological, and consistency expectations

Reverse-chronological is the simplest correct baseline: order by `created_at` descending, full stop. It's deterministic and cheap — the cache's sorted-set score *is* the ordering, no extra compute needed.

A ranked feed reorders that candidate set by a relevance score (engagement prediction, recency decay, author affinity) computed by a separate ranking service, invoked *after* the candidate set is pulled from cache and *before* hydration, scoring only a few hundred candidates rather than the whole graph. Ranking layers on top of the same candidate-generation pipeline — it does not replace fan-out, it consumes fan-out's output.

Consistency expectations worth stating explicitly:

- **Read-your-own-write for the author**: strongly consistent, served from a fast author-local path, not dependent on fan-out completing.
- **Follower visibility**: eventually consistent, with a target propagation window (say, p99 under 5 seconds) that's acceptable because nobody notices a few seconds' delay before a friend's post appears.
- **Ranking freshness**: engagement signals feeding the ranking model tolerate staleness of seconds to low minutes; a perfectly fresh score on every read isn't worth the latency cost.

### Pagination, gap handling, and deletes/edits propagation

**Pagination** must use cursors derived from the feed's own ordering key, not row offsets. A cursor encodes `(score, post_id)` of the last item returned; the next page is "entries with a lower score, tie-broken by post_id" — stable even as new posts get inserted between requests. Because the cache list is capped, very deep scrolling eventually runs off the cached window; fall back to a slower path querying the post store per followee, clearly slower but rare.

**Gap handling**: if a follower was offline when a burst of posts arrived and their cache fell behind (a lagging fan-out worker, a briefly evicted key), the client should never silently show a gap as if nothing were missing. Two workable fixes: stamp each response with a "generated at" watermark so the client detects discontinuity and triggers a background refill; or periodically reconcile a small recent window against the post store, self-healing small gaps without a full rebuild.

**Deletes and edits** need explicit propagation, not just a database update.

- *Delete*: removing a post from the post store is necessary but not sufficient — the ID may still sit in thousands of cached lists. The cheap fix: leave the dangling ID in caches and have hydration drop any ID that no longer resolves (a tombstone check), instead of actively scrubbing every cache entry.
- *Edit*: since the cache holds only IDs, an edit requires no cache invalidation — hydration always fetches current content, so edits are visible on the very next read. This is the strongest argument for keeping the cache ID-only: edits and deletes become read-time concerns instead of write-fan-out concerns.

## Trade-offs

| Approach | Read latency | Write cost | Complexity | Consistency | Ops burden |
|---|---|---|---|---|---|
| Pure fan-out-on-read | High (fan-in per read) | Very low | Low | Naturally fresh | Low, but read scales with follower count |
| Pure fan-out-on-write | Very low (cache hit) | High, scales with followers | Medium | Eventually consistent (seconds) | Breaks for high-follower accounts |
| Hybrid (push + pull for celebrities) | Low for nearly all reads | Moderate, capped by threshold | High | Eventually consistent, slight extra variance for celebrities | Requires reclassifying accounts as counts cross the threshold |
| Cache full post bodies | Very low, no hydration hop | Same as ID-only push | Medium | Edits/deletes need active invalidation | Higher memory footprint |
| Cache post IDs only (recommended) | Low, one batched hydration call | Same as above | Medium | Edits/deletes handled at read time | Lower memory, simpler invalidation |

## Failure Modes and Pitfalls

**Thundering herd on a viral post.** An account crosses the celebrity threshold mid-virality — it started small and suddenly gets shared widely. If classification is checked once and rarely refreshed, a formerly-small account can be mid-fan-out when it should already have gotten hybrid treatment, and your workers get buried. Re-evaluate the threshold per-post at publish time using current follower count.

**Fan-out worker backlog during outages.** If a downstream cache shard goes down or a deploy misbehaves, the fan-out queue keeps growing because writes keep arriving at their steady rate. Without backpressure, the backlog takes hours to drain even after the root cause is fixed, during which propagation latency silently degrades from seconds to hours. Alert on queue depth and worker lag explicitly, not just error rates.

**Hot shard on a mega-account's follower list.** Even in the hybrid model, the read-time pull path for celebrity accounts can become a hot key if millions of readers hit the same lookup simultaneously — cache that path aggressively and separately from the general feed cache.

**Treating the cache as the source of truth.** A common mistake: a system where, if the cache entry disappears, the post is effectively gone. The cache must always be reconstructable from the post store plus the social graph, so eviction and cold starts are non-events instead of data-loss incidents.

**Ignoring the private-account and block-list case.** Fan-out audience isn't just "followers" — it's followers minus anyone blocked, filtered by whether the account is private. Computing audience at fan-out time with stale graph data can leak a post to someone just blocked — worth raising unprompted in an interview.

## Real-World Systems

Large-scale feed systems across the industry converge on the same core idea covered here — precompute and push for the common case, pull or hybridize for extreme fan-out — even though implementation details differ. Systems handling hundreds of millions of active users generally maintain a dedicated in-memory or SSD-backed tier for per-user timeline materialization, separate from the durable content store, precisely because read volume dwarfs write volume, matching the estimation math above.

The "celebrity problem" — a small number of accounts with follower counts orders of magnitude above the median, making naive push infeasible — is a widely discussed pattern across engineering blogs from major social platforms, and the hybrid push/pull split described here is the standard mitigation referenced in public talks and postmortems about timeline architecture.

Ranking layers at large feed products are typically built as a separate scoring service consuming candidates generated by the fan-out/caching layer, rather than as part of the storage layer itself — this separation of "candidate generation" from "ranking" mirrors the two-stage retrieve-then-rank pattern used broadly across recommendation systems, not just feeds.

Media handling is close to universal across these systems: original uploads go to durable object storage, a transcoding pipeline produces the variants actually served, and a CDN sits in front of all of it — post metadata stores hold only references, never bytes.

## Interview Q&A

**Q: Why not just fan out every post to every follower's cache, always, and skip the hybrid complexity?**
Follower distributions are power-law — a handful of accounts with tens of millions of followers would generate write volumes that dwarf the rest of the write budget for a single post, as the worked cost comparison shows. The hybrid split bounds worst-case write amplification.

**Q: How would you decide the threshold for "high-follower" accounts in the hybrid model?**
Pick it empirically: find the follower count above which fan-out volume for that cohort starts to dominate total cost, and set the threshold there. It's a capacity decision to monitor, not a fixed constant.

**Q: What happens to a user's feed if the cache is completely cold, e.g., after a cache cluster failover?**
The feed service falls back to a slower path: pull recent posts per followee directly from the post store and merge — slower but correct, and it doubles as the cache-warming mechanism. The cache must always be a derived view, never authoritative.

**Q: How do you keep the author's own view of a just-published post fast, given that fan-out is asynchronous?**
Serve it from a small, fast, author-scoped path rather than making the author wait for their own fan-out job — the author's read path doesn't have to be the same code path as followers'.

**Q: How does ranking change the caching strategy?**
It doesn't fundamentally change it — the cache still stores candidate IDs from fan-out; ranking is a scoring pass applied right before hydration. What changes is you fetch a slightly larger candidate window than the page size, to give the ranker room to reorder.

**Q: What's the biggest mistake people make when caching feed content?**
Caching full post bodies instead of just IDs. It bloats memory 5–10x and turns every edit or delete into a fan-out-style invalidation problem, instead of a single row update the next hydration picks up automatically.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Fan-out-on-write | The post is copied to every follower's storage | A post's ID (and light metadata) is pushed into each follower's precomputed feed list at publish time, ahead of any read |
| Fan-out-on-read | Reads are inherently slow | Feed assembly is deferred until read time, merging content from followees on demand instead of precomputing it |
| Hydration | Just means "loading data" | Turning a list of post IDs into full post content by batch-fetching from the post store and media references |
| Feed cache | A cache of rendered feed pages | A per-user ordered list of post IDs (plus scores), not rendered HTML or full post bodies |
| Candidate generation | Same thing as ranking | The retrieval step assembling the pool of eligible posts a ranker will later score — happens before ranking, not as part of it |
| Eventual consistency | The data might be permanently wrong | A follower's feed reflects a new post within a bounded, typically short, propagation window — not immediately, but reliably |
| Cursor-based pagination | An opaque version of page numbers | Pagination keyed on the last-seen item's ordering value, immune to insertions/deletions shifting offsets mid-scroll |
| Write amplification | A generic term for "writes are slow" | The multiplicative growth in write operations caused by fanning one logical write out to many destinations (one post becoming N cache writes) |
| Tombstone | Requires actively deleting every reference everywhere | A marker indicating a post is deleted, checked lazily at hydration time so stale cache entries are silently dropped without a cleanup job |
| Celebrity problem | Only about famous individual users | Any account whose follower count is large enough that naive fan-out-on-write for it alone threatens system write capacity |

## Further Reading

- [Twitter's engineering blog: "Timelines at scale"](https://blog.twitter.com/engineering/en_us/topics/infrastructure) — background on the push/pull hybrid model for celebrity accounts in a large-scale timeline system.
- [Meta Engineering blog](https://engineering.fb.com/) — periodic posts on news feed ranking infrastructure and the separation of candidate generation from ranking at large scale.
- [Instagram Engineering: "Designing Instagram's next generation feed"](https://instagram-engineering.com/) — public discussion of feed candidate generation and ranking layering.
- Kleppmann, *Designing Data-Intensive Applications* — chapters on replication and caching provide the general theory behind the eventual-consistency trade-offs used throughout this lesson.
- [Redis documentation on Sorted Sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/) — the canonical data structure for implementing the per-user feed cache described in the deep dive.
- [AWS Architecture Blog: caching strategies](https://aws.amazon.com/builders-library/) — general reference on cache-aside patterns and invalidation trade-offs applicable to the ID-only caching model recommended here.
