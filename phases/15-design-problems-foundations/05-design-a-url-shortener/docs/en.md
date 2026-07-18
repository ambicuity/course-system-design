# Design A URL Shortener

## The Problem

You're asked to design a service that takes an arbitrarily long URL and hands back a short one — something like `sho.rt/k7Qz2p` — such that visiting the short link redirects to the original destination. On the surface this sounds like a CRUD app with a mapping table. It is not, and a real production system exposes that quickly.

The difficulty is the shape of the traffic, not the redirect logic. Reads dominate writes by one or two orders of magnitude: people click short links far more often than anyone creates one. The service has to answer in single-digit milliseconds, because a slow redirect delays every page that embeds the link, and it has to stay correct for years, because a link printed on a billboard or buried in a five-year-old text thread cannot break. You're also building a namespace — a finite, shared set of short codes — and must allocate from it without collisions or central bottlenecks.

Layered on top are sub-problems that look small individually but interact in surprising ways: 301 vs. 302 has real caching consequences; custom aliases collide with your key-generation strategy; expiry needs cleanup that doesn't touch the hot path; and the system is an attractive phishing target, so abuse handling isn't optional. The happy path is easy — the failure modes, the scale numbers, and the trade-offs are the actual exercise.

## Requirements and Scope

**Functional requirements**

- Given a long URL, return a short URL (fixed-domain host plus a short code).
- Given a short URL, redirect the client to the original long URL.
- Support optional custom aliases (user-chosen code instead of a generated one).
- Support optional expiration (a link stops resolving after a given date).
- Track basic click analytics (count, referrer, timestamp) without slowing the redirect.

**Nonfunctional requirements**

- **Availability over strict consistency** on the redirect path — a link should basically always resolve; a brand-new link taking a few seconds to become globally visible is fine.
- **Low latency**: p99 redirect latency under ~10 ms server-side.
- **High read:write ratio**: plan for roughly 100:1 reads to writes.
- **Durability**: once created, a mapping must not silently disappear before its expiry.
- **Uniqueness**: two different long URLs must never resolve from the same short code.
- **Scale target**: 500 million new links per month, with a corpus expected to keep growing for at least 10 years without exhausting the code space.

**Scoping questions worth asking out loud**

- Do we need custom aliases and branded domains, or just auto-generated codes?
- Is click analytics a hard requirement, or are batched counts good enough?
- Do links expire by default, or only when a user opts in?
- Is there an authenticated "my links" dashboard, or an anonymous fire-and-forget utility?
- Do we need link editing (repointing a code), or are mappings immutable once created?
- Real-time malicious-URL screening, or is takedown-after-report acceptable for v1?

## Back-of-the-Envelope

**Worked example: write QPS.**
500 million new links per month → 500,000,000 / 30 / 86,400 ≈ 193 writes/sec average. Traffic isn't flat, so plan for a ~5× peak multiplier: ~965, call it ~1,000 writes/sec at peak.

**Worked example: read QPS.**
At a 100:1 read:write ratio, average reads/sec ≈ 193 × 100 = 19,300. At the same 5× peak multiplier that's ~96,500 — round to ~100,000 redirects/sec at peak. That single number should shape the architecture: this is a read-scaling problem, not a write-scaling problem.

**Worked example: storage over 10 years.**
Total links created ≈ 500,000,000/month × 12 × 10 = 60 billion rows. Per-row estimate: code (~7 bytes) + long URL (~100 bytes) + metadata (~40 bytes) ≈ 150 bytes; add index overhead at ~1.5× → ~225 bytes effective. 60,000,000,000 × 225 bytes ≈ 13.5 TB over 10 years — easily shardable across a modest fleet.

**Worked example: cache memory footprint.**
Classic 80/20 skew: 20% of links drive 80% of redirect traffic. At ~8.64 billion redirects/day at peak (100,000/sec × 86,400s), the hot working set is a smaller distinct-URL count — say 50 million actively-resolved links. At ~150 bytes/entry (code + URL only) that's 50,000,000 × 150 ≈ 7.5 GB, fitting in memory on one well-provisioned node and sharding comfortably across 3-5 nodes with failover headroom.

**Worked example: bandwidth.**
A redirect response is tiny — a 301/302 with a `Location` header, ~300 bytes on the wire. At peak 100,000 redirects/sec: 100,000 × 300 ≈ 30 MB/sec ≈ 240 Mbps, trivial for a modern load-balancer fleet. Bandwidth isn't the constraint — connection count and per-request latency are.

These numbers set the shape of the design: writes are low and go through a normal database path with light coordination; reads are enormous and must be served mostly from cache; storage is large in aggregate but easily partitioned; and the real cost center is keeping the redirect path fast under 100K+ QPS, not squeezing bytes.

## High-Level Architecture

```mermaid
flowchart LR
    U["Client browser"] --> LB["Load balancer"]
    LB --> API["Shortening API"]
    LB --> RD["Redirect service"]
    API --> KG["Key generation service"]
    API --> DB[("Mapping store, sharded")]
    RD --> Cache[("Redirect cache")]
    Cache -. miss .-> DB
    RD --> Q["Async event queue"]
    Q --> AN["Analytics pipeline"]
    KG --> KP[("Reserved key pool")]
```

Two logically separate services share the same data: a **shortening API** on the write path and a **redirect service** on the read path. The split matters because they scale differently — the redirect service is horizontally replicated behind a cache and tuned purely for latency, while the shortening API is tuned for correctness under concurrent key allocation.

On write, a client posts a long URL to the shortening API, which asks the key generation service for an unused code, writes `(code → long_url, metadata)` to the sharded mapping store, and returns the short URL. On read, a client requests `sho.rt/<code>`; the redirect service checks an in-memory cache first, falls back to the mapping store on a miss, populates the cache, and returns an HTTP redirect. Click events go onto an async queue rather than a synchronous write, so analytics never sits on the critical path.

## Deep Dives

### API design for shorten and redirect

Keep the write and read APIs deliberately asymmetric — different clients, different guarantees.

```text
POST /api/v1/links
  body: { "longUrl": "https://example.com/some/very/long/path?x=1", "customAlias": "optional", "expiresAt": "optional-iso8601" }
  200: { "shortUrl": "https://sho.rt/k7Qz2p", "code": "k7Qz2p", "expiresAt": null }
  409: alias already taken
  422: invalid or unreachable-looking longUrl

GET /{code}
  301 or 302, Location: <longUrl>
  404: unknown or expired code
```

The shorten endpoint should validate the incoming URL (well-formed scheme, an 8 KB length cap, reject `javascript:` and other non-http(s) schemes) and be idempotent-friendly: a client retrying a POST after a timeout shouldn't mint five codes for the same URL. A short dedup window — hash `(owner, long_url)`, check a short-TTL cache before minting — handles that without a hard global uniqueness constraint on long URLs, which would wrongly block two different users shortening the same popular link.

### 301 vs 302 trade-off

A small HTTP detail with outsized consequences — worth reasoning through explicitly rather than picking one by default.

| | 301 Moved Permanently | 302 Found (temporary) |
|---|---|---|
| Browser caching | Browser caches the redirect and may never hit your server again for that code | Browser does not cache; every click hits your service |
| Your analytics | Broken — cached clients bypass you, so click counts undercount | Accurate — every click is observed |
| Server load | Lower, since repeat clients skip your redirect service | Higher, since every click is a live request |
| Ability to change destination later | Effectively impossible once clients cache it | Fully flexible, can repoint or expire at will |

If click analytics or the ability to edit/expire a link are requirements — usually true for a product, not a toy redirector — use **302**. It costs server load, which is exactly why the read path needs to be cache-backed and horizontally scaled: you're deliberately trading capacity for control. Reach for 301 only when a link is certainly immutable and losing accurate click data is fine — an internal vanity redirect that never changes, say.

### Short-key math: base62 and length needed for target scale

A short code is typically drawn from `[a-zA-Z0-9]`, 62 symbols (base62). The question: how many characters comfortably cover your namespace?

**Worked example.** From the storage estimate above, we need 60 billion links over 10 years plus headroom. 62^n gives the namespace size for `n` characters:

- 62^5 ≈ 916 million — nowhere near enough.
- 62^6 ≈ 56.8 billion — close to the 10-year target but almost no headroom.
- 62^7 ≈ 3.52 trillion — covers 60 billion links with ~58× headroom, enough to absorb decades of growth and a sparse allocation strategy without exhausting the space.

So **7 characters** is the right length here, and it's why 6-8 character codes show up in most real shorteners — sized against realistic namespace projections, not chosen arbitrarily. Base64 buys a denser encoding (64^7 ≈ 4.4 trillion) but introduces `+` and `/`, which need escaping and look wrong in a link meant to be typed or read aloud — not worth it.

### Key generation: hash-and-resolve vs pre-generated pool vs counter+base62

The crux of the write path — three common approaches trade off differently.

```mermaid
flowchart TD
    A["New long URL arrives"] --> B{"Key generation strategy"}
    B --> C["Hash long URL, truncate, check collision"]
    B --> D["Pop key from pre-generated pool"]
    B --> E["Increment global counter, base62-encode"]
    C --> F["Retry with salt on collision"]
    D --> G["Mark key used, return"]
    E --> H["Return encoded key"]
```

**Hash-and-resolve.** Hash the long URL (optionally salted with a timestamp or user id), base62-encode the first 7 characters, and check if that code is taken. If it is and points to a *different* URL, re-salt and retry. Needs no coordination service, but collisions cost real work at scale — retry loops show up under load, and every write costs at least one extra read.

**Pre-generated key pool.** A background job continuously generates random unused 7-character codes into an "available keys" queue. The shortening API just pops one under a lock and marks it used — no collision check needed, since uniqueness was guaranteed at population time. The hot write path becomes a simple dequeue, at the cost of a generator worker fleet and a claim mechanism guarding against double-checkout.

**Counter + base62.** Run a monotonically increasing global counter (sharded or Snowflake-style) and base62-encode the result directly. This guarantees uniqueness by construction — zero collision checks, zero pre-generation pipeline. The catch: naive sequential counters produce guessable codes, leaking creation order and volume and making enumeration trivial unless you obfuscate the counter (XOR, bit-rotate) before exposing it.

| Strategy | Collision handling | Write-path cost | Predictability | Operational overhead |
|---|---|---|---|---|
| Hash-and-resolve | Retry loop on collision | 1+ extra read per write | Not guessable | Low — no extra service |
| Pre-generated pool | None needed at write time | Single dequeue | Not guessable (random) | Medium — background generator + claim coordination |
| Counter + base62 | None, unique by construction | Single increment | Guessable unless obfuscated | Medium — needs a coordinated counter (sharded or Snowflake-style) |

For most production systems, a pre-generated pool or obfuscated counter is the pragmatic choice: both avoid collision retries on the hot path, and the pool additionally decouples key supply from the live request path, valuable when write QPS spikes unpredictably.

### Storage schema, the read-heavy path, and caching

A minimal relational schema is enough; you don't need anything exotic for the mapping itself:

```sql
CREATE TABLE links (
    code            VARCHAR(10)  PRIMARY KEY,
    long_url        TEXT         NOT NULL,
    owner_id        BIGINT       NULL,
    created_at      TIMESTAMP    NOT NULL DEFAULT now(),
    expires_at      TIMESTAMP    NULL,
    is_disabled     BOOLEAN      NOT NULL DEFAULT false
);
CREATE INDEX idx_links_owner ON links(owner_id);
```

Shard this table by a hash of `code` once a single node can no longer hold the working set — since `code` is the only hot-path lookup key, hash-partitioning gives even distribution and every redirect hits exactly one shard.

The read path is where the design lives or dies given the 100,000 QPS peak. Put a cache in front of the mapping store, keyed by `code`, holding just `code → long_url` plus an expiry flag — not the full row. Use cache-aside: check cache, miss reads the shard, populate with a TTL, return the redirect. Because links are effectively immutable once created, invalidation is close to a non-issue. The only triggers are explicit: a link disabled for abuse, or expiry — both rare and deliberate.

The two branches below diverge only after the cache lookup — everything before and after that fork is identical, which is exactly why the cache absorbs the vast majority of the 100,000 QPS peak instead of the mapping store:

```mermaid
sequenceDiagram
    participant C as Client
    participant RD as Redirect service
    participant Cache as Redirect cache
    participant DB as Mapping store

    C->>RD: GET /{code}
    RD->>Cache: lookup code
    alt cache hit
        Cache-->>RD: return long_url
    else cache miss
        Cache-->>RD: miss
        RD->>DB: read shard by code
        DB-->>RD: return long_url, expires_at
        RD->>Cache: populate entry with TTL
    end
    RD-->>C: 301 or 302 with Location header
```

On a hit, the round trip never touches the mapping store at all — that's the whole point of sizing the cache to the working set rather than the full dataset. On a miss, the extra shard read only happens once per TTL window per code, since the populate step means the next request for that same code is a hit again.

### Custom aliases and reserved words

Custom aliases break the "collision-free by construction" property counters and pools give you for free, because now the user picks the string. Before accepting an alias, check it against existing codes, a reserved-word list (`api`, `admin`, `login`, `www`, product names, profanity), and a length/character-set constraint (e.g., 3-20 chars, `[a-zA-Z0-9_-]`). Case sensitivity is a real policy call: it enlarges the namespace but confuses users who read links aloud or retype them, which is why many shorteners normalize to case-insensitive. Since aliases are a small minority of volume, a synchronous uniqueness check on the write path is fine here.

### Expiry and cleanup

Expiry must be enforced on read without becoming a write burden, and cleaned up in the background without touching the hot path.

On read, check `expires_at` (and `is_disabled`) as part of the normal lookup — an expired link returns 404 or a friendly "expired" page instead of a redirect, no special-cased flow needed. The more interesting piece is reclaiming storage and, with a counter or pool strategy, the code itself. Run a low-priority background sweep (hourly or daily) that finds rows past `expires_at` and either soft-deletes them (flip `is_disabled`, keep a grace period for accidental expiry) or hard-deletes and returns the freed code to the pool. Never run this sweep synchronously with reads, and rate-limit its write throughput so it doesn't compete with live traffic for shard I/O.

### Analytics hooks and abuse considerations

Click analytics should never sit in the redirect's critical path — fire-and-forget an event (code, timestamp, coarse geo/referrer, hashed IP) onto a queue as the last thing the handler does, and let a separate consumer batch those into whatever store powers a dashboard. If the queue backs up, the redirect still succeeds — analytics degrades gracefully, redirects never do.

Abuse is not optional to think about: a URL shortener is a generic building block for hiding a malicious destination behind a trusted domain, so phishing is the default abuse case. At minimum, screen submitted URLs against a threat-intel blocklist (e.g., Google Safe Browsing) at creation time, rate-limit creation per account/IP, and support fast takedown — disabling a code should take effect within the cache TTL, not a deploy. Because 302s keep every click flowing through your service, you get a free abuse lever: block a reported code's redirects in real time, which a cached 301 would make impossible.

## Trade-offs

| Decision | Option A | Option B | Latency | Complexity | Consistency | Ops burden |
|---|---|---|---|---|---|---|
| Redirect type | 301 (permanent) | 302 (temporary) | 301 faster after first hit (cached) | Similar | N/A | 301 lower load; 302 needs a cache sized for full traffic |
| Key generation | Hash-and-resolve | Pre-generated pool | Pool faster (no collision check) | Hash simpler; pool needs a generator service | Both strongly consistent on uniqueness | Pool adds a background worker fleet |
| Mapping store | Relational (sharded) | Wide-column/KV | KV typically lower tail latency at scale | Relational supports secondary indexes | Relational strongly consistent by default; KV often eventually consistent | KV scales more automatically; relational sharding is manual |
| Cache topology | Single large cluster | Per-region + async replication | Per-region far lower latency globally | Per-region adds staleness handling | Single cluster trivially consistent; per-region has propagation delay | Per-region multiplies operational surface |
| Analytics ingestion | Synchronous write | Async queue + batch consumer | Async keeps redirect fast | Async needs a queue and consumer pipeline | Async is eventually consistent (fine here) | Async is more parts but isolates failure |

The theme: almost every real choice trades a little consistency or operational surface for a large latency win on the read path, since reads run at 100,000+ QPS while writes, at ~1,000 QPS peak, have slack for stronger guarantees.

## Failure Modes and Pitfalls

- **Skipping the estimation.** Without working out that reads outnumber writes ~100:1, you'll naturally propose a single database with no cache, and it falls over the moment someone asks "what happens at 100K redirects/sec."
- **Sequential counters exposed directly as codes.** Without obfuscation, scrapers can enumerate every link by incrementing the code, and infer daily creation volume from the gap between codes issued a day apart.
- **Cache stampede on a newly popular link.** A viral link can have its cache entry evicted under memory pressure right as traffic spikes, sending a burst of concurrent requests at the same database row. Mitigate with request coalescing or a longer TTL for hot keys.
- **Forgetting long URLs need validation, not just storage.** Accepting `javascript:alert(1)` or an internal-only address (SSRF via redirect) is a real bug — validate scheme, reject non-http(s) destinations, and watch for open-redirect chaining if you ever fetch the destination server-side.
- **301 caching that outlives your ability to fix a mistake.** If a link pointed at the wrong destination and even a few clients got a 301 before you caught it, that redirect is burned into their browser cache permanently.
- **Clock skew in expiry.** Comparing `expires_at` against server-local time instead of UTC across shards causes links to expire early or late depending on which node served the read.
- **Stale reserved-word and storage-cap assumptions.** New subdomains get added over time and a stale denylist lets through colliding aliases; likewise, uncapped long-URL length at the API boundary lets a handful of oversized rows dominate storage.

## Real-World Systems

Bitly, one of the most widely used commercial link shorteners, has publicly described operating at a scale of billions of clicks and using distributed key-value stores plus heavy caching to keep redirect latency low — the redirect is the product's core latency-sensitive surface.

TinyURL, one of the earliest shorteners, popularized the short-host-plus-opaque-code pattern, and its longevity — many mid-2000s links still resolve today — demonstrates why treating mappings as effectively permanent is the reasonable default: durability trumps namespace reclamation for this kind of product.

Google's `goo.gl` (discontinued in 2019, with existing links kept resolving for years afterward) is a public example of the operational tail risk here: even after a company stops accepting new links, it typically must keep redirect infrastructure running for years, since old links live in content it doesn't control.

Twitter's `t.co` wraps every posted link automatically, specifically to enable click analytics and malicious-link screening rather than to save characters — an illustration of the 302-plus-analytics trade-off being the right default when observability matters more than raw redirect speed.

Branded shorteners run by large platforms (e.g., `amzn.to`) typically layer custom-alias and campaign-tracking features on the same base architecture — for commercial products, trackable aliases are often the monetized product, with the plain generated code as a free-tier fallback.

## Interview Q&A

**Q: Why is a URL shortener considered a "systems design classic" if the core logic is just a key-value lookup?**
Because the interesting engineering is entirely in the non-functional requirements — extreme read:write skew, tight latency SLAs, a shared exhaustible namespace — not the CRUD logic. It's a compact vehicle for testing whether you reason about scale and trade-offs rather than just data modeling.

**Q: How would you handle a short code that suddenly gets 10x normal traffic (a viral link)?**
Rely on the cache absorbing the spike since the mapping is immutable and cache-friendly by nature; add request coalescing so a miss doesn't trigger a thundering herd against the database; consider a longer TTL or replicating that one hot entry across more cache nodes.

**Q: How do you prevent the same long URL from generating multiple short codes on a client retry?**
Add a short-TTL dedup cache keyed on a hash of `(owner_id, long_url)` that the shortening API checks before minting; a matching recent request returns the existing short URL instead of allocating a new one.

**Q: What happens when your key generation counter service goes down?**
With a counter, that's a hard write outage unless it's sharded (worker-ID-prefixed ranges) so no single instance is a point of failure. With a pre-generated pool, the API keeps serving from a locally cached batch of pre-claimed keys even while the generator is briefly unavailable.

**Q: How would you support click-time analytics without slowing down redirects?**
Never compute analytics inline; push a lightweight event onto an async queue as the last non-blocking step, and let a separate job aggregate it into whatever store powers the dashboard, fully decoupled from redirect latency.

**Q: How do you decide short code length, and what if you get it wrong?**
Pick alphabet size and target volume over your planning horizon, then find the smallest `n` where `alphabet_size^n` gives comfortable headroom, since sparse or obfuscated allocation burns through the space faster than dense sequential IDs. Getting it wrong low forces a migration to longer codes, so keep old-length codes valid indefinitely alongside new ones.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Base62 encoding | It's a hashing algorithm | A positional numeral system using 62 symbols (`0-9`, `a-z`, `A-Z`) to encode an integer or hash into a compact, URL-safe string |
| 301 redirect | It's just "the recommended one" | HTTP status meaning the resource permanently moved; browsers and caches may cache it indefinitely and skip the origin on future requests |
| 302 redirect | It's a worse or deprecated version of 301 | HTTP status meaning the resource is temporarily elsewhere; clients must re-request the origin each time, which is what keeps click tracking possible |
| Cache-aside pattern | The cache and database stay in sync automatically | A strategy where the app checks the cache first, and on a miss reads the database and populates the cache — the two can transiently diverge |
| Collision (key generation) | It only matters for hash-based approaches | Any case where key generation produces a code already mapped to a different long URL, requiring detection and retry |
| Sharding | It's the same thing as replication | Splitting a dataset across independent storage nodes by a partition key (here, the short code) so no single node holds everything |
| Idempotency (here) | The API can be retried safely no matter what | Repeating the same logical request does not create duplicate, divergent state |
| Cache stampede | It's just "too much traffic" | Many concurrent requests for the same freshly-evicted or newly-hot key simultaneously miss and hit the backing store at once, multiplying load |
| Working set (cache) | It means "all the data" | The subset of stored data accessed frequently enough to be worth keeping in fast memory — typically far smaller than the full dataset |
| Reserved word list | It's a one-time setup task | An actively maintained denylist of alias strings barred from custom short codes because they collide with existing or future routes or brand terms |

## Further Reading

- [Bitly Engineering Blog](https://word.bitly.com/) — public posts on scaling redirects and infrastructure at a major commercial link shortener.
- [RFC 7231, Section 6.4 — HTTP Redirection](https://www.rfc-editor.org/rfc/rfc7231#section-6.4) — the spec defining 301/302 semantics and caching implications.
- [Google Safe Browsing API documentation](https://developers.google.com/safe-browsing) — the canonical reference for screening submitted URLs against malicious-site lists.
- [Amazon DynamoDB documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) — how a partition-key store handles point lookups by key, this design's core access pattern.
- [Redis documentation — Caching patterns](https://redis.io/docs/latest/develop/get-started/) — official docs on cache-aside and TTL management referenced above.
- ["Sharding Pinterest: How we scaled our MySQL fleet" — Pinterest Engineering Blog](https://medium.com/pinterest-engineering/sharding-pinterest-how-we-scaled-our-mysql-fleet-3f341e96ca6f) — partitioning a relational store by key, in production.
