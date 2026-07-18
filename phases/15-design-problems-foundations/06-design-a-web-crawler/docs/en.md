# Design A Web Crawler

## The Problem

You're asked to build a system that starts from a handful of known pages and, without further human input, discovers and downloads a meaningful fraction of the public web — billions of pages across tens of millions of hosts, updated on wildly different schedules, some of them actively hostile to being crawled at all. The naive version — fetch a URL, extract its links, fetch those too — works fine for a few thousand pages on a laptop. It collapses completely at the scale and adversarial conditions of the real web.

What makes this hard isn't the HTTP client code. The web is an unbounded, self-referential, adversarial graph. Some sites want to be indexed and serve clean HTML fast. Others serve an infinite calendar of "next day" links that never terminates. Others silently rate-limit you, ban your IP after ten requests, or return megabytes of auto-generated junk that only looks like content. You control none of this. Your crawler has to be polite enough not to knock over small sites, aggressive enough to make progress against a graph that's effectively infinite, and paranoid enough to survive traps, duplicates, and failures that are guaranteed to happen at scale even when each individual failure is rare.

The interview version of this question really tests three things: can you reason about scale — queueing, storage, bandwidth, memory — with real numbers; can you design a frontier and dedup strategy that keeps a distributed system from repeating work or getting stuck; and do you understand that "crawl the web" is a politeness and scheduling problem as much as a fetching problem. Get the frontier and dedup design right and the rest — parsers, queues, blob storage — is mostly a matter of choosing components you already know.

## Requirements and Scope

### Functional requirements

- Given a set of **seed URLs**, discover and fetch as many reachable pages as possible within a defined scope.
- Extract outbound links from fetched pages and feed them back into the crawl.
- Respect `robots.txt` and any crawl-delay directives per host.
- Store fetched content plus metadata (fetch time, HTTP status, content hash) somewhere queryable by downstream consumers — a search indexer, an analytics pipeline, whatever the crawler feeds.
- Avoid re-fetching content that hasn't meaningfully changed, and avoid indexing near-duplicate pages.
- Periodically **recrawl** already-seen pages, at a rate proportional to how often each page actually changes.

### Nonfunctional requirements

- **Scale**: crawl on the order of **1 billion distinct pages per month**, across roughly **50 million hosts**.
- **Throughput**: sustain several hundred fetches/sec on average, with headroom for multi-thousand/sec bursts.
- **Politeness**: no more than one request every 1–2 seconds to a given host by default, tunable per host from `robots.txt` or observed latency.
- **Fault tolerance**: a fetcher, DNS resolver, or storage shard crashing should lose seconds of in-flight work, not the whole frontier.
- **Extensibility**: new content types (PDFs, feeds, sitemaps) should be addable without redesigning the frontier.
- **Freshness**: high-value pages (news homepages) recrawled within hours; low-value static pages can go months between recrawls.
- **Storage efficiency**: content compressed and deduplicated — you shouldn't store the same press release mirrored across 400 syndication sites 400 times.

### Scoping questions worth asking

- General crawl or scoped to a vertical (e-commerce, news)? Scope changes the parser and dedup strategy.
- Do we need JavaScript rendering, or is static HTML fetching acceptable? That's a 10x+ cost difference.
- Is there a hard politeness/legal requirement, or is this an internal crawl of trusted domains?
- What's the downstream consumer — search index, training corpus, diffing tool? That defines what "storage" means.
- Do we need historical versions, or only the latest snapshot?
- Does the fetcher fleet need geographic distribution, or is one region fine?

## Back-of-the-Envelope

**Worked example: monthly volume and QPS.** Target: 1 billion (1e9) pages/month.

```
seconds per month ≈ 30 × 86,400 = 2,592,000 s
average QPS = 1,000,000,000 / 2,592,000 ≈ 386 pages/sec
```

Crawl traffic is bursty — fetchers idle on slow hosts, then catch up. Assume a 5x peak-to-average ratio:

```
peak QPS ≈ 386 × 5 ≈ 1,930 → round to ~2,000/sec
```

That's the number you provision fetcher capacity, DNS throughput, and storage write throughput against.

**Worked example: storage footprint.** Assume average raw page size 150 KB, compressing ~5:1:

```
compressed size/page ≈ 150 KB / 5 = 30 KB
monthly content ≈ 1e9 × 30 KB = 30,000,000,000 KB = 30 TB
```

Add metadata (URL, timestamp, status, hash — ~1 KB/page):

```
metadata ≈ 1e9 × 1 KB = 1 TB
```

Link graph, assuming 80 outbound links/page stored as 16-byte edges:

```
edges ≈ 1e9 × 80 = 8e10; graph ≈ 8e10 × 16 bytes = 1.28 TB
```

Total: roughly **30 TB content + ~2.3 TB metadata/graph ≈ 32 TB per monthly batch**. Twelve months of raw retention plus triple replication pushes you into petabyte territory within a couple of years — exactly why aggressive dedup matters more than raw disk cost tolerance.

**Worked example: bandwidth.** At 386 pages/sec average and 150 KB/page:

```
sustained ≈ 386 × 150 KB ≈ 58 MB/s ≈ 464 Mbps
peak (2,000/sec) ≈ 2,000 × 150 KB ≈ 300 MB/s ≈ 2.4 Gbps
```

That means multi-gigabit aggregate egress/ingress — a single-box fetcher is a nonstarter; this has to be a horizontally partitioned fleet.

**Worked example: seen-set memory.** If discovered URLs outnumber fetched pages ~10:1 (duplicates, tracking variants, skipped pages), the seen-set needs to track ~10 billion URLs. A Bloom filter at 1% false-positive rate needs ~9.6 bits/element:

```
bloom filter size ≈ 10e9 × 9.6 bits / 8 ≈ 12 GB
```

Twelve gigabytes fits in RAM on one well-specced node, or shards trivially — the whole point of a Bloom filter over a database row per URL.

## High-Level Architecture

The crawler is a pipeline that loops back on itself: fetched pages produce links that feed the same queue that produced the page just fetched.

```mermaid
flowchart LR
    A["Seed URLs"] --> B["URL Frontier"]
    B --> C["Fetcher pool"]
    C --> D["DNS cache / resolver"]
    C --> E["Robots.txt cache"]
    C --> F["HTML / content parser"]
    F --> G["Link extractor"]
    F --> H["Content dedup (simhash)"]
    G --> I["URL normalizer + seen-set (Bloom filter)"]
    I --> B
    H --> J["Content store (blob storage)"]
    F --> K["Metadata store"]
    C --> L["Host politeness scheduler"]
    L --> B
```

One fetch cycle:

1. The **frontier** hands URLs to fetchers, respecting per-host politeness — never two in-flight requests to a host closer together than its crawl-delay.
2. A **fetcher** resolves the host via **DNS cache**, checks cached **robots.txt**, and issues the request if allowed.
3. A **parser** extracts text/DOM, computes a **content fingerprint** (simhash or hash) for dedup, and extracts links.
4. Extracted links pass through a **URL normalizer** and **seen-set** check (Bloom filter first, authoritative store second) before re-entering the frontier.
5. New content lands in a **content store** keyed by content hash; structured metadata lands in a **metadata store** used for querying and recrawl scheduling.
6. A **host politeness scheduler** tracks per-host timing and feeds the frontier's per-host queues so no host gets hammered regardless of in-flight link volume.

The frontier and seen-set are what everything else depends on — most of the interesting design decisions live there.

## Deep Dives

### Scale, components, and the fetch loop

A crawler is not one program — it's independently scalable services connected by queues, each with a different bottleneck:

| Component | Bottleneck | Scales by |
|---|---|---|
| URL Frontier | queue throughput, per-host fairness | sharding by host hash |
| Fetchers | network I/O, connection setup | horizontal pool, connection reuse |
| DNS resolver | resolution latency | local caching, negative-cache TTLs |
| Parser | CPU (DOM parsing) | horizontal, stateless workers |
| Dedup / seen-set | memory (membership checks) | sharded Bloom filters + backing store |
| Content store | write throughput, storage cost | object storage, content-addressed keys |

The **DNS cache** is easy to under-design: a naive crawler resolves per URL, and at a few thousand req/sec that becomes a self-inflicted denial-of-service against your own resolver. A crawler-grade DNS layer caches successful resolutions (respecting TTL), caches NXDOMAIN too, and resolves asynchronously so one slow host doesn't block fetchers working elsewhere.

The **content store** should be content-addressed — keyed by a hash of the content, not the URL — so ten mirrors of the same press release store the bytes once with ten lightweight pointers.

### Politeness: robots.txt and per-host pacing

Politeness is a hard constraint, not an optimization. Ignore it and you get IP-banned by the sites you most want data from, or your operator gets blocklisted entirely.

Two mechanisms enforce it:

1. **`robots.txt` compliance.** Before first fetching a host, retrieve and cache its `/robots.txt`. Parse `Disallow` rules for your user-agent (falling back to `*`), honor any `Crawl-delay`, and cache parsed rules with a TTL so you're not refetching before every request.
2. **Per-host pacing**, independent of robots.txt. Cap concurrent connections per host (2–4), enforce a minimum inter-request delay, and back off further on elevated latency or 429/503 responses.

The frontier splits into two layers: a small set of **front queues** ordered by priority/freshness, and many **back queues**, one per active host.

```mermaid
flowchart TD
    A["Front queues (priority buckets)"] --> B["Router: pick next URL by priority"]
    B --> C["Back queue: host A"]
    B --> D["Back queue: host B"]
    B --> E["Back queue: host C"]
    C --> F["Host-A timer: next-allowed-at"]
    D --> G["Host-B timer: next-allowed-at"]
    E --> H["Host-C timer: next-allowed-at"]
    F --> I["Fetcher pulls when timer elapsed"]
    G --> I
    H --> I
```

Fetchers never pull directly from priority queues — only from a host's back queue once its timer has elapsed. This is what actually enforces one-request-per-host-per-interval: a single global queue either violates politeness (if a host's burst is fetched immediately) or stalls the whole pipeline (if it isn't).

### Deduplication: URLs and content

Dedup happens at two layers, and conflating them is a common mistake.

**URL-level dedup** stops re-enqueueing the same URL. It requires normalization first — otherwise `https://Example.com/Page?b=2&a=1#x` and `http://example.com/page?a=1&b=2` look like different URLs. Normalization typically:

- lowercases scheme and host
- removes default ports
- resolves relative paths and `.`/`..` segments
- strips fragments
- sorts query parameters and drops known tracking parameters (`utm_source`, session IDs)

Checking "seen before" against 10+ billion normalized URLs is too costly with an exact index on every extraction — the job for a **Bloom filter**: a probabilistic set answering "definitely not present" or "possibly present" in a small, fixed memory footprint (~12 GB for 10 billion URLs, worked above). "Possibly present" triggers an authoritative check; "definitely not present" skips it — the majority case, and where the savings come from. A false positive here just means occasionally skipping a genuinely new URL, a cheap price for avoiding a lookup on nearly every already-seen link.

**Content-level dedup** catches different URLs serving identical or near-identical content — mirrors, syndicated articles, boilerplate templates with one unique paragraph. Exact duplicates: a straight hash (SHA-256) of normalized content. Near-duplicates — same article, different ad slot or nav bar — need a fingerprint tolerant of small changes. **Simhash** does this: near-identical inputs produce fingerprints with small Hamming distance, so "roughly the same content" becomes "hashes differing in a few bits," checkable efficiently across billions of stored fingerprints.

```mermaid
flowchart LR
    A["Normalized URL"] --> B{"In Bloom filter?"}
    B -- "definitely not seen" --> C["Enqueue to frontier"]
    B -- "maybe seen" --> D["Check authoritative seen-set store"]
    D -- "not actually seen" --> C
    D -- "confirmed seen" --> E["Drop"]
    F["Fetched content"] --> G["Compute simhash fingerprint"]
    G --> H{"Hamming distance < threshold?"}
    H -- "yes, near-duplicate" --> I["Store metadata only"]
    H -- "no, novel" --> J["Write to content store"]
```

### Crawler traps and infinite spaces

Parts of the web are, practically, infinite: calendar widgets with an unending "next month" link, faceted-search pages generating a new URL per filter permutation, session-ID-bearing links that mint a unique URL per request, symlink loops on misconfigured file servers. Undefended, a crawler will sink its whole fetch budget into one pathological host and make zero progress elsewhere.

Layered defenses:

- **Per-host fetch budgets** — cap pages fetched per host per window; deprioritize once exhausted.
- **URL length and path-depth limits** — reject or deprioritize URLs beyond a sane length, or with repeated path segments (`/a/a/a/a/...`).
- **Duplicate-pattern detection** — if a host's "different" URLs fingerprint as near-identical content at a high rate, throttle it sharply.
- **Max crawl depth from seed**, tunable per objective, bounding exploration of any subtree.
- **Query-parameter allowlisting** for known trap patterns (calendar/session parameters) dropped before reaching the frontier.

No single defense is airtight; together they bound the damage one pathological host can do.

### Distributed crawling, recrawl scheduling, failure recovery

**Partitioning.** The natural partition key is the **host** (or registrable domain), not the URL. Partitioning by host keeps all politeness state — rate limiters, robots cache, DNS cache — co-located on one shard, avoiding cross-node coordination to answer "am I allowed to hit this host again?" Consistent hashing over host names routes each host's traffic to the same node, rebalancing only when nodes join or leave.

```mermaid
flowchart LR
    A["Host: example.com"] --> B["hash(host) mod N"]
    C["Host: news.example.org"] --> B
    B --> D["Crawler node 1"]
    B --> E["Crawler node 2"]
    B --> F["Crawler node 3"]
    D --> G["Owns politeness/DNS/robots state for its hosts"]
```

**Recrawl scheduling.** Not every page deserves the same freshness. Assign each URL a **change-frequency estimate** (how often has content-hash changed across recent fetches) and a **priority weight** (inbound links, category), then compute next-recrawl as roughly `now + base_interval / (change_frequency × priority_weight)`.

**Worked example:** a news homepage changing on ~80% of daily checks gets recrawled every 4 hours. A doc page unchanged across 6 checks over 3 months stretches to 30 days. At 1B pages/month, if even 5% are high-churn needing daily recrawl, that's 50 million pages/day just for freshness — roughly 580 QPS of recrawl-only traffic layered on top of discovery traffic, which is why freshness scoring must be a first-class scheduling input.

**Failure recovery.** At this scale, failures are a background rate, not an edge case. Checkpoint frontier state (pending/in-flight URLs, per-host timers) frequently enough that a node crash loses seconds, not hours. Treat fetches as idempotent and retryable with backoff. Hosts failing consistently should trip a **circuit breaker** that parks their queue on a slow retry schedule rather than burning fetcher capacity on a host that's clearly down. Dead-letter queues for persistently failing URLs keep them from crowding out URLs likely to succeed.

## Trade-offs

| Design choice | Throughput/Latency | Complexity | Cost | Freshness/Consistency | Ops Burden |
|---|---|---|---|---|---|
| Single-node BFS crawler | Fine to a few thousand pages | Low | Low | No freshness scheduling | Trivial |
| Host-partitioned distributed crawler | Scales to billions | High | Higher | Freshness tractable per-host | Per-shard monitoring |
| Exact seen-set (DB row/URL) | Slower checks at scale | Low conceptually | High (IOPS for 10B+ rows) | Always exact | Standard DB ops |
| Bloom filter + backing store | Fast, in-memory | Medium | Low (single-digit GB RAM) | Small false-positive rate | Periodic resizing |
| Static HTML fetch only | Fast, cheap | Low | Low | Misses JS-rendered content | Simple |
| Headless-browser rendering | 10–50x slower/costlier | High | High | Captures JS content | Significant (crashes, leaks) |
| Global request queue | Simple | Low | Low | Politeness violated under bursts | Simple until a ban happens |
| Front/back queue frontier | Slightly higher dequeue latency | Medium-High | Similar | Politeness and priority respected | Tuning queue counts/timers |

## Failure Modes and Pitfalls

- **Refetching robots.txt on every request** instead of caching it — can double request volume and trip rate limits you'd otherwise avoid.
- **DNS as an unbounded synchronous call** — without caching and async resolution, DNS becomes the dominant latency cost and one slow host stalls unrelated fetchers.
- **One global FIFO queue** — the most common design mistake; either violates per-host politeness or lets one host's burst starve the rest of the crawl.
- **No crawler-trap defenses** — a misconfigured calendar or pagination widget can quietly consume a disproportionate share of crawl budget.
- **Exact-match dedup only** — you'll store thousands of byte-different but semantically identical pages without content fingerprinting.
- **Ignoring `Retry-After` and 429/503** — backing off correctly is the difference between sustained access and an IP ban.
- **Unbounded redirect chains** — cap hops (5–10) and treat overflow as a failure, not an infinite retry.
- **Decompression bombs** — a tiny gzip response expanding to gigabytes can exhaust fetcher memory; cap decompressed size.
- **Clock/TTL drift across nodes** — skews "next recrawl" times, starving or hammering busy hosts.
- **No circuit breaker for chronically-down hosts** — wastes fetcher capacity re-attempting a host that's been down for hours.

## Real-World Systems

**Googlebot** is the best-known production crawler. Publicly documented behavior includes a per-site crawl budget that scales with a site's perceived importance and server capacity, robots.txt and `noindex` compliance, and separate crawl paths for JavaScript rendering versus static HTML because rendering is far more expensive per page. Google Search Central describes crawl-rate and crawl-demand concepts at a conceptual level without exposing internal architecture.

**Common Crawl** has run a public, nonprofit crawl continuously since 2011, publishing free datasets in **WARC** format — the same archival format the Internet Archive uses. Its architecture and output are fully public, making it a rare real-world reference for how a production-scale monthly crawl actually structures its stored data.

**Internet Archive's Heritrix** is an open-source crawler built for "save every byte" archival crawling rather than search indexing, with public source code. It illustrates a different trade-off: Heritrix keeps every historical version of a page, where a search-oriented crawler usually only wants the latest.

**Mercator**, described in a widely cited late-1990s research paper from Compaq/DEC's Systems Research Center, is one of the earliest published designs for front-queue/back-queue politeness and a pluggable crawler architecture. Much of today's crawler vocabulary — "politeness," per-host back queues — traces to that published research lineage rather than to any single company's internal system.

**Bing and other commercial crawlers** follow broadly similar principles — host-based politeness, priority-weighted recrawl, large distributed fetch fleets — though the specific scheduling and ranking signals behind crawl priority aren't publicly detailed the way Common Crawl's pipeline is.

## Interview Q&A

**Q: How would you prevent your crawler from getting stuck in a crawler trap?**
Layer defenses rather than relying on one: per-host fetch budgets, URL-pattern heuristics (excessive depth, repeated segments), and content-fingerprint checks that detect a host serving near-identical content across "different" URLs and throttle it. No single check is airtight; the combination bounds the damage.

**Q: Why partition the frontier by host instead of by URL hash?**
Politeness state — rate limiters, robots cache, DNS cache — is inherently per-host. Scattering a host's URLs across nodes by URL hash would require cross-node coordination just to check recent request timing. Partitioning by host keeps that state co-located with no coordination needed.

**Q: Why use a Bloom filter instead of a database check for seen URLs?**
At tens of billions of discovered URLs, an exact database check on every extraction becomes a dominant latency and IOPS cost. A Bloom filter answers "definitely new" in-memory in constant time for most checks, falling back to the authoritative store only for the small "maybe seen" fraction — trading a tunable false-positive rate for far fewer expensive lookups.

**Q: How do you decide how often to recrawl a page?**
Combine observed change frequency (how often the content hash has actually changed) with a priority weight reflecting importance (inbound links, category). High-churn, high-priority pages get hour-scale intervals; static, low-priority pages stretch to weeks or months — recrawl effort tracks actual value instead of hitting every URL on one schedule.

**Q: What happens when a host starts returning 429s or 503s?**
Treat it as a signal to back off, not a transient error. Respect `Retry-After`; otherwise apply exponential backoff scoped to that host only. If the pattern persists, trip a circuit breaker parking that host's queue on a long retry interval rather than continuing to burn fetcher capacity.

**Q: How would you detect near-duplicate content?**
Use a fingerprint tolerant of minor differences — simhash — rather than an exact hash. Similar documents produce fingerprints with small Hamming distance, so pages differing only in ad slots, timestamps, or nav boilerplate are still recognized as duplicates.

**Q: Where does JavaScript rendering fit, and what does it cost?**
Static fetching misses client-rendered content, so you need a headless-browser tier for pages that require it. That tier is an order of magnitude or more slower and costlier per page, so production crawlers apply it selectively — to hosts or page types known to need it — as a separately scaled problem from static fetching.

**Q: How do you avoid losing progress when a crawler node crashes?**
Checkpoint frontier state (pending/in-flight URLs, per-host timers) on a short interval, and make fetches idempotent and safely retryable so a lost in-flight URL simply requeues instead of causing double-processing. Acceptable loss should be seconds, not the time it takes to notice and manually recover.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| URL Frontier | Just a queue of URLs to fetch | A prioritized, host-partitioned scheduler deciding not just *what* to fetch next but *when*, enforcing politeness and freshness priority |
| Robots.txt | A legally binding access rule | A voluntary convention (RFC 9309) that well-behaved crawlers choose to honor; it has no technical enforcement of its own |
| Politeness policy | Just "don't crawl too fast" | A per-host rate/concurrency constraint derived from crawl-delay plus adaptive backoff on observed host behavior |
| Bloom filter | A hash set that's just "a faster dictionary" | A probabilistic membership structure with no false negatives but a tunable false-positive rate, trading exactness for memory savings |
| Simhash | A cryptographic hash for exact duplicates | A locality-sensitive fingerprint where similar inputs land close in Hamming distance, built to detect *near*-duplicates |
| Crawler trap | Just a broken link | A URL structure producing effectively infinite distinct URLs, capable of consuming unbounded crawl budget if undetected |
| WARC | A crawler-specific proprietary format | Web ARChive, a standardized container format for captured content plus request/response metadata |
| Seed URL | The only source of new URLs | The initial starting set for a crawl; nearly all subsequent URLs come from link extraction, not the seed list |
| Crawl budget | A fixed global quota | A per-host allotment of fetch capacity scaling with that host's importance and server capacity |
| Content fingerprint | The same thing as a URL hash | A hash (or locality-sensitive hash) over *fetched content*, used for dedup independent of the serving URL |
| Canonicalization | Just lowercasing a URL | Full normalization: scheme/host case, default ports, path resolution, fragment removal, query-parameter ordering/filtering |
| Freshness | The same as recrawl frequency | A score combining change rate and importance, used *to compute* a recrawl interval — not the interval itself |

## Further Reading

- [Mercator: A Scalable, Extensible Web Crawler (Heydon & Najork, 1999)](https://citeseerx.ist.psu.edu/document?doi=10.1.1.28.6817) — the foundational published design behind front/back-queue politeness architectures.
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — the standardized specification for `robots.txt` parsing.
- [Common Crawl documentation](https://commoncrawl.org/overview) — a fully public large-scale crawl pipeline and dataset.
- [Internet Archive Heritrix source and docs](https://github.com/internetarchive/heritrix3) — an open-source, production-grade archival crawler.
- [Google Search Central: How Googlebot crawls](https://developers.google.com/search/docs/crawling-indexing/googlebot) — official crawl-rate and crawl-demand concepts.
- [Charikar, "Similarity Estimation Techniques from Rounding Algorithms" (2002)](https://www.cs.princeton.edu/courses/archive/spring04/cos598B/bib/CharikarEstim.pdf) — the paper underlying simhash.
- [Bloom, "Space/Time Trade-offs in Hash Coding with Allowable Errors" (1970)](https://dl.acm.org/doi/10.1145/362686.362692) — the original Bloom filter paper.
- [WARC file format specification (ISO 28500)](https://iipc.github.io/warc-specifications/specifications/warc-format/warc-1.1/) — the archival container format used across crawl projects.
