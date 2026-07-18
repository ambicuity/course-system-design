# Proximity Service

## The Problem

You've been asked to build the backend behind a "near me" feature — the kind of thing that powers a store locator, a food-delivery app showing nearby restaurants, or a dating app surfacing people within a few kilometers. The experience is deceptively simple: give the service your coordinates and a radius, get back a ranked list of the closest matches. Under the hood, this is one of the few design problems where the *data model itself* — points scattered across a two-dimensional surface — is fundamentally incompatible with the tools most engineers reach for first.

The reason it's hard isn't the query logic, it's the geometry. A relational database index answers one-dimensional questions efficiently: "give me everything where `price BETWEEN 10 AND 20`." Latitude and longitude are two independent dimensions, and "nearby" is a *radius* around a point, not a range on either axis alone. Bolt a circular search onto indexes built for linear ordering and you either scan far more rows than needed, or build a second, purpose-built structure to carve the world into searchable regions. Real deployments also have wildly uneven density — a single block in a dense downtown might hold 4,000 businesses while an equivalent-sized rural region has three — and that non-uniformity breaks naive partitioning in ways that don't show up until you're at scale.

There's a second axis of difficulty: freshness versus throughput. Listings change — a shop closes, relocates, or a delivery zone shifts — and those writes are rare compared to read volume, but they still need to land in the index without taking the read path down for maintenance. Get the split wrong and you either serve stale results for hours, or rebuild your spatial index synchronously on every write and tank P99 latency. This lesson works through the indexing options, the read and write paths, and how proximity services actually fail in production.

## Requirements and Scope

**Functional requirements**

- Given a user's coordinates and a search radius, return up to `K` nearby businesses ranked by distance (default `K = 20`, configurable up to 50).
- Support an optional category filter (coffee, hardware, pharmacy, etc.) combined with the distance search.
- Business owners can create, update, and deactivate listings, including changing the location.
- Return partial results gracefully if fewer than `K` matches exist within the requested radius, rather than expanding the radius silently.

**Out of scope (for this lesson)** — tracking live, constantly-moving entities (rideshare drivers, delivery couriers) is a related but distinct problem with its own consistency trade-offs; we're scoping this to relatively static points of interest, and calling out where the design would change for moving points.

**Nonfunctional requirements — worked numbers**

- **Scale:** 40 million active business listings worldwide.
- **Traffic:** read-heavy by roughly three orders of magnitude over writes.
- **Latency:** P99 under 200 ms for a search request; P50 under 60 ms.
- **Freshness:** a business location change should be reflected in search results within 5 minutes — eventual consistency is acceptable here, strict consistency is not required.
- **Availability:** 99.9% for the read path (roughly 8.7 hours of allowed downtime per year); the write path can tolerate a slightly lower bar since it's not user-facing in real time.
- **Global footprint:** requests should be served from the region closest to the user; the geo index needs to be shardable by geography.

**Scoping questions worth asking in an interview or a design doc before you commit to an approach:**

- Are we only searching static points of interest, or do we also need to locate moving entities (people, vehicles)? This changes the write amplification story completely.
- What's the maximum radius a client can request — 1 km or 500 km? Unbounded radius changes the fan-out math a lot.
- Do we need to combine distance ranking with business quality signals (ratings, sponsorship), or is pure distance sufficient?
- Is a single global index acceptable, or do compliance/data-residency requirements force per-region isolation?
- How stale can results be after a business moves, and is "briefly missing from search" an acceptable failure mode, or does it need to be "briefly duplicated in two places"?

## Back-of-the-Envelope

**Worked example — request volume.** Assume the app has 12 million daily active users, and each one triggers a proximity search an average of 4 times a day (opening the app, panning the map, changing a filter).

```
Total daily requests = 12,000,000 users × 4 searches/day = 48,000,000 requests/day
Average QPS          = 48,000,000 / 86,400 seconds ≈ 555 QPS
```

Real traffic isn't flat — lunch and evening commute produce sharp peaks. Using a peak-to-average multiplier of 8× (typical for consumer local-search traffic):

```
Peak QPS ≈ 555 × 8 ≈ 4,440 QPS
```

That's the number the read path has to be provisioned for, not the 555 average — provisioning for average traffic is a classic way to get paged during lunch rush.

**Worked example — storage footprint.** Each business record needs an identifier, coordinates, a geohash key for indexing, a name, a category, and some metadata:

```
business_id   8 bytes
latitude      8 bytes (double)
longitude     8 bytes (double)
geohash key  12 bytes (string, precision 7-8)
name         ~30 bytes average
category_id   4 bytes
misc/flags   ~50 bytes
-------------------------------
core record  ~120 bytes
```

For 40 million listings: `40,000,000 × 120 bytes ≈ 4.8 GB` for the bare indexing fields. Full business documents (hours, photos references, descriptions) run closer to 400 bytes average, giving `40,000,000 × 400 bytes ≈ 16 GB` for the metadata store. With three-way replication for durability, total footprint across both stores lands around 60–80 GB — small enough that the hot portion of the index can live entirely in memory on a handful of nodes, which matters a lot for latency.

**Worked example — bandwidth.** A response carrying 20 results at roughly 100 bytes each (id, name, lat/lng, distance, category) plus envelope overhead is about 2 KB:

```
Peak egress ≈ 4,440 QPS × 2 KB ≈ 8.9 MB/s
```

Trivial by modern standards — bandwidth is never the bottleneck here; the spatial index lookup is.

## High-Level Architecture

Here's the shape of the system: a read path optimized for fast radius lookups, and a write path that updates the source of truth first and propagates into the index asynchronously.

```mermaid
flowchart TD
    A["Mobile / web client"] --> B["API gateway"]
    B --> C["Proximity service"]
    C --> D["Geo index cache (Redis)"]
    C --> E["Geo index shards"]
    C --> F["Business metadata store"]
    G["Business owner portal"] --> H["Business write API"]
    H --> I["Business DB (source of truth)"]
    I --> J["Change stream / queue"]
    J --> K["Index builder"]
    K --> E
    K --> D
```

Walking through the flow: a client sends coordinates and a radius to the **API gateway**, which routes to the **proximity service**. That service first checks the **geo index cache** for the relevant grid cells; on a miss it queries the **geo index shards**, which store a mapping from spatial grid cells to business IDs. Once it has a candidate set of IDs, it fetches display data (name, hours, rating) from the **business metadata store**, computes exact distances, ranks, and returns the top `K`.

On the write side, a business owner edits a listing through a separate **write API** that persists directly to the **business DB** — the single source of truth, normalized and easy to query by ID. That write emits an event onto a **change stream**, consumed by an **index builder** worker that computes the new grid cell(s) for the updated coordinates and pushes incremental updates into the geo index shards and invalidates the relevant cache entries. The read path never blocks on this pipeline; it only sees the update once the index builder has caught up, which is the deliberate eventual-consistency trade-off from the requirements above.

## Deep Dives

### Finding businesses near me — why a B-tree range query falls apart

The instinctive first design is: store `(lat, lng)` as two columns in a relational table, put a B-tree index on each, and query `WHERE lat BETWEEN :minLat AND :maxLat AND lng BETWEEN :minLng AND :maxLng`. It looks like a bounding-box query, and it compiles, so it's tempting to ship. It falls apart for three reasons.

First, a composite or single-column B-tree can only efficiently satisfy a range predicate on *one* of the two columns — the planner picks whichever index it estimates is more selective, filters using that, then scans and re-checks the second predicate row by row. Two independent one-dimensional indexes don't compose into a two-dimensional one.

Second, even where the bounding box narrows things down, a box is not a circle. You over-fetch (everything in the enclosing square) then post-filter by actual distance, so your candidate set is roughly `4/π ≈ 1.27×` larger than needed in the ideal case — and far worse in practice, since dense B-tree scans on skewed data don't degrade gracefully.

Third, and most damning at scale: this approach has zero awareness of density. A bounding box downtown and the same-sized box in a rural area return wildly different row counts, so there's no way to size a "good" box a priori — pick small and under-fill sparse areas, pick large and blow the latency budget in dense ones. What you want is a structure that adapts its granularity to local density, which is exactly what geospatial indexes are built for.

### Geospatial indexing: geohash, quadtree, and hierarchical cell systems

There are three broad families of index used in production geospatial systems, and picking between them is the central design decision of this lesson.

**Geohash** encodes a `(lat, lng)` pair into a single string by recursively bisecting latitude and longitude ranges and interleaving the resulting bits, then base32-encoding the result. The key property: a longer shared prefix usually means two points are closer together, so nearby points cluster under nearby prefixes, and ordinary string indexing (a B-tree on a string column, or a sorted set) can do a "prefix range" query.

**Worked example — geohash precision.** Each additional character roughly halves the cell dimensions in one axis:

| Geohash length | Approx. cell width × height |
|---|---|
| 1 | ~5,000 km × 5,000 km |
| 2 | ~1,250 km × 625 km |
| 3 | ~156 × 156 km |
| 4 | ~39.1 × 19.5 km |
| 5 | ~4.9 × 4.9 km |
| 6 | ~1.2 × 0.6 km |
| 7 | ~153 × 153 m |
| 8 | ~38 × 19 m |

Pick precision 6-7 for a "restaurants within 2 km" query, and you're indexing at roughly the right cell granularity without over- or under-partitioning.

Geohash's well-known wart is the **boundary problem**: two points a meter apart can land in completely different top-level cells if they straddle a boundary, because the encoding is a space-filling curve (Z-order), not a true distance metric. A naive "match on my cell's prefix" query silently misses points closer than some it *did* find. The fix — non-negotiable in a real implementation — is to always search the user's cell *and* its eight neighbors (a 3×3 grid).

```mermaid
flowchart LR
    subgraph grid ["3x3 neighbor expansion around the user"]
        NW["NW cell"] --- N["N cell"] --- NE["NE cell"]
        W["W cell"] --- U["User cell"] --- E["E cell"]
        SW["SW cell"] --- S["S cell"] --- SE["SE cell"]
    end
```

**Quadtree** takes the opposite approach: instead of a fixed encoding, it recursively subdivides space *only where points are dense*, giving small cells in crowded areas and large cells in empty ones. Each node covers a bounding box; when a leaf accumulates more than some threshold of points, it splits into four children.

```mermaid
flowchart TD
    R["Root (world bounding box)"] --> Q1["NW quadrant"]
    R --> Q2["NE quadrant"]
    R --> Q3["SW quadrant"]
    R --> Q4["SE quadrant (dense, over 500 points)"]
    Q4 --> Q4a["NW"]
    Q4 --> Q4b["NE"]
    Q4 --> Q4c["SW"]
    Q4 --> Q4d["SE"]
```

**Worked example — quadtree memory.** Say we split a leaf once it holds more than 500 businesses. For 40 million listings:

```
Minimum leaves     ≈ 40,000,000 / 500        = 80,000 leaves
Total nodes (leaves + internal, ~4/3 factor) ≈ 80,000 × 4/3 ≈ 106,000 nodes
Tree structure cost ≈ 106,000 × 100 bytes/node ≈ 10.6 MB
Business ID storage ≈ 40,000,000 × 8 bytes ≈ 320 MB
```

The tree skeleton itself is nearly free; the dominant cost is just storing the IDs at the leaves, and the whole structure comfortably fits in memory on a single modern host — the reason to shard it in production is availability and query isolation, not capacity.

Quadtrees adapt beautifully to density but are awkward to shard and rebalance online (a split or merge touches a subtree, not a single independent key), and they don't serialize into a plain database column the way a geohash string does.

**Hierarchical cell systems** — Google's S2 (which tiles the sphere using a projected cube and a Hilbert curve for better locality than geohash's Z-order) and Uber's H3 (which tiles the earth in hexagons, avoiding the distortion and neighbor-count irregularity of square cells) — solve the boundary and distortion problems more rigorously than geohash while still producing an indexable cell ID. They cost more engineering complexity to adopt but are the right call once you need consistent neighbor semantics (a hexagon always has exactly 6 neighbors; a square cell's neighbor count and adjacency get weird at certain grid boundaries) or true great-circle distance accuracy at global scale.

### Read path, hot cells, and the QPS math behind it

The chosen read path: convert the caller's coordinates into a geohash cell at the target precision, look up that cell plus its 8 neighbors, union the candidate business IDs, fetch their exact coordinates, compute true distance (haversine, not flat Euclidean — flat distance formulas get measurably wrong once you're tens of kilometers apart), sort, and truncate to `K`.

```mermaid
flowchart LR
    Q["User (lat, lng), radius"] --> H["Encode to geohash, precision 6"]
    H --> N["Look up cell + 8 neighbors"]
    N --> C["Union candidate business IDs"]
    C --> D["Fetch coordinates + metadata"]
    D --> R["Haversine distance, sort, take top K"]
```

**Worked example — read QPS at the index layer.** Each incoming search fans out to 9 cells:

```
Peak search QPS         = 4,440
Cell lookups per search = 9
Effective cell lookups  = 4,440 × 9 ≈ 40,000 lookups/sec
```

That 40,000/sec number is what actually has to be served fast, not the 4,440 top-level requests. This is exactly where caching earns its keep: city centers, transit hubs, and popular neighborhoods are **hot cells** — a small number of geohash prefixes account for a disproportionate share of traffic (the classic long-tail skew you see in any location-based product). Caching the hottest few thousand cells in Redis, with a TTL long enough to absorb bursts but short enough to respect the freshness SLA, typically pushes hit rates above 90% in practice:

```
Cache hit ratio      = 90%
Lookups reaching shards = 40,000 × (1 - 0.90) = 4,000 lookups/sec
```

4,000 lookups/sec spread across a handful of index shard replicas, each comfortably capable of 5,000-10,000 simple key lookups/sec, is a solved problem — the entire design exists to turn an unmanageable fan-out into a manageable, cacheable one. Skip the neighbor-cell caching layer and you're serving the full 40,000/sec from cold storage, which is where P99 latency budgets quietly die.

### Write path, index rebuilds, and sharding the index

Writes are rare (tens of QPS) but they can't be allowed to touch the hot read path synchronously — recomputing a geohash and updating a shard on every write, inline with the read traffic, would mean read and write load compete for the same lock on the same hot structure.

```mermaid
sequenceDiagram
    participant O as Business owner
    participant W as Write API
    participant DB as Business DB
    participant Q as Change queue
    participant IB as Index builder
    participant IDX as Geo index shards
    O->>W: Update business location
    W->>DB: Persist new lat/lng
    DB->>Q: Emit change event
    Q->>IB: Deliver event
    IB->>IDX: Upsert new cell entry
    IB->>IDX: Remove stale cell entry
```

The business DB stays the single source of truth, keyed by business ID, and is trivially consistent for owner-facing reads ("did my edit save?"). The **index builder** is a separate worker pool consuming a change stream — it recomputes the geohash (or quadtree leaf) for the new coordinates, upserts the business ID into the new cell's posting list, and removes it from the old cell if the location changed enough to cross a cell boundary. This is also where you enforce the 5-minute freshness SLA: track consumer lag on the change queue and alert if it exceeds a few minutes.

Sharding the geo index itself is done by hashing the geohash *prefix* (not the full key) across shards, so that geographically close cells land on different shards — this deliberately spreads a hot city's traffic across the cluster rather than dedicating one shard to one metro area and letting it become a hotspot.

```mermaid
flowchart LR
    A["Geohash prefix (2 chars)"] --> B["Consistent hash function"]
    B --> C["Shard 1"]
    B --> D["Shard 2"]
    B --> E["Shard 3"]
    B --> F["Shard N"]
```

The alternative — sharding by contiguous geography, e.g., "shard 1 owns North America" — is simpler to reason about but reintroduces the density problem at the shard level: some geographic shards will always run hotter than others, and resharding to rebalance is a much bigger operation than reshuffling a hash ring.

## Trade-offs

| Approach | Query pattern | Latency | Implementation complexity | Storage cost | Consistency model | Ops burden |
|---|---|---|---|---|---|---|
| Naive lat/lng range scan (B-tree) | Bounding box + post-filter | Poor at scale, degrades with density | Lowest — no new infra | Lowest | Strong (reads hit source of truth) | Low, until it falls over |
| Geohash (string prefix index) | Cell + 8-neighbor union | Good, cacheable | Low — encodes to existing string/sorted-set indexes | Low | Eventual (async index) | Moderate — must handle boundary cases explicitly |
| Quadtree | Adaptive spatial subdivision | Good, naturally density-aware | Higher — custom structure, harder to shard/rebalance | Low (structure is cheap; IDs dominate) | Eventual | Higher — online rebalancing is nontrivial |
| S2 / H3 hierarchical cells | Cell ID + neighbor traversal | Good, most geometrically accurate | Highest — new library, new mental model for the team | Low | Eventual | Moderate once adopted, steep initial learning curve |

A second, smaller trade-off worth naming explicitly: synchronous vs. asynchronous index updates on write. Synchronous updates give you zero staleness window but couple read and write latency and make the read path fragile to write spikes. Asynchronous updates (the approach used above) decouple the two paths entirely at the cost of a bounded staleness window — for a proximity search on largely static businesses, that trade is almost always worth it; it stops being worth it the moment you're indexing genuinely real-time moving entities, which is why rideshare-driver-matching systems use a different design.

## Failure Modes and Pitfalls

- **Boundary blindness.** Forgetting to query neighbor cells (searching only the user's exact geohash cell) silently drops legitimately nearby results just across a cell edge. It's the most common first-implementation bug, and rarely shows up in testing because test coordinates are picked at "nice" points, not near real boundaries.
- **Wrong precision choice.** Too coarse and every query returns thousands of irrelevant candidates; too fine and a legitimate radius search spans dozens of cells, multiplying fan-out. Precision must match the *typical* requested radius; wildly different supported radii need multiple precision tiers.
- **Hot cell / hot shard skew.** A stadium during a game or a dense downtown core produces order-of-magnitude more traffic against a handful of cells than the rest of the map combined. Without cell-level caching, that traffic concentrates on whichever shard owns those cells — and it doesn't average out.
- **Flat-plane distance math.** Using Euclidean distance on raw lat/lng instead of haversine introduces meaningful error past a few kilometers, and breaks outright near the poles or the antimeridian (±180°) — an easy bug to ship since it looks correct for every test case drawn from one city.
- **Index staleness masquerading as a bug.** An owner edits an address, refreshes, and doesn't see the change — not a bug, but the async rebuild pipeline lagging its SLA, usually from the change-queue consumer falling behind during a spike. Alert on consumer lag directly; don't wait for a support ticket.
- **Cache stampede on invalidation.** Invalidating a hot cell's cache entry the instant it changes, without a lock or staggered TTL, means the next burst of reads all miss simultaneously and hammer the shard at once. Use jittered TTLs or lock-and-rebuild instead of hard invalidate-on-write for hot cells.
- **Treating moving points like static ones.** Extend this to live couriers and the write-volume assumption inverts completely — writes become as frequent as reads, and the caching layer that made static search cheap becomes a source of staleness for a use case needing near-real-time accuracy.

## Real-World Systems

Uber publishes engineering write-ups on **H3**, its open-source hexagonal hierarchical spatial index, built because square-grid systems like geohash have irregular neighbor counts and distorted cell shapes that complicate matching riders to nearby drivers and computing surge zones; H3 is open source and used well beyond Uber today.

Google's **S2 geometry library** underlies spatial indexing in several Google products and has been adopted broadly outside Google too; it projects the sphere onto a cube and orders cells with a Hilbert curve, giving better locality guarantees than a naive Z-order curve, and is a common choice when correctness of neighbor and containment queries at global scale matters more than simplicity.

**MongoDB** ships a native `2dsphere` index for geospatial queries, letting you store GeoJSON points and run `$near`/`$geoWithin` directly against a document store rather than hand-rolling a geohash scheme — reasonable when your metadata already lives in MongoDB and you don't want a second specialized system.

**Redis** has first-class geospatial commands (`GEOADD`, `GEOSEARCH`) built on sorted sets keyed by a geohash-derived score — essentially a productionized version of the geohash-plus-cache approach in this lesson, and a good reference implementation to read.

**Elasticsearch** offers `geo_point` fields with `geohash_grid` aggregations, commonly used for map-based pin clustering, illustrating that geohash's prefix property is useful for more than radius search alone — the same structure supports variable-resolution map clustering.

## Interview Q&A

**Q: Why not just use a relational database's built-in spatial index (like PostGIS) instead of building a custom geohash or quadtree layer?**
A production-grade spatial extension like PostGIS actually implements the same ideas discussed here (typically an R-tree variant) under the hood, so "use PostGIS" is a legitimate answer if the interviewer is fine with an off-the-shelf solution. The deeper question they're usually probing is whether you understand *why* a plain B-tree fails and what structure replaces it — naming PostGIS without being able to explain that is a red flag.

**Q: How do you handle a search radius that spans a very large area, like 200 km?**
Widen the geohash precision (fewer characters) for that request so each cell covers a larger area, keeping the number of cells you fan out to roughly constant regardless of requested radius. Supporting multiple precision tiers selected by requested radius is the standard fix; using one fixed precision for all radii is the mistake.

**Q: What happens if a business is exactly on a geohash cell boundary and the neighbor-cell expansion still misses it?**
With correct 3x3 (or full ring) neighbor expansion this shouldn't happen for the immediate 8 neighbors, but it can still happen at the edge of that expanded search area itself. The practical mitigation is to slightly over-fetch past the requested radius and filter precisely by true distance after retrieval, rather than trusting cell membership alone as the final answer.

**Q: How would this design change if we needed to track moving entities like delivery couriers instead of static businesses?**
Write volume would roughly match or exceed read volume, so the async batch-rebuild index pipeline described here becomes the bottleneck. You'd move toward an in-memory, frequently-refreshed spatial structure (or a system purpose-built for this, like a live grid updated on every location ping) and likely relax historical durability guarantees since only current position matters.

**Q: How do you keep the geo index consistent across regions if you're running a global deployment?**
You generally don't insist on strong cross-region consistency — replicate the geo index asynchronously per region and accept that a business edit made in one region takes a little longer to appear in another region's read replica. This mirrors the same eventual-consistency trade-off already made for the single-region index builder, just applied at a larger geographic scope.

**Q: Why choose a hexagonal grid (H3) over a square grid (geohash) if both solve prefix-based indexing?**
Squares have inconsistent neighbor semantics — a cell's diagonal neighbors are farther away than its edge neighbors, and neighbor count can vary at certain grid seams — while every hexagon has exactly six equidistant neighbors, which simplifies "expand outward by one ring" logic and reduces distance distortion. The cost is a steeper learning curve and less native tooling support compared to a simple string-based geohash.

**Q: How would you test that your radius search is actually correct?**
Build a reference implementation using brute-force haversine distance against every point in a small synthetic dataset, then assert that the indexed search returns the identical result set for a battery of randomized query points — including ones deliberately placed near geohash cell boundaries and near the antimeridian/poles, since those are exactly the cases naive implementations get wrong.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Geohash | A hash in the cryptographic sense (fixed-size, non-locality-preserving) | A string encoding of a lat/lng pair produced by interleaving recursively bisected coordinate bits, such that shared prefixes correlate with spatial proximity |
| Quadtree | A balanced tree like a B-tree, with uniform node sizes | A tree that recursively subdivides 2D space into four quadrants only where point density requires it, giving small cells in dense areas and large cells in sparse ones |
| S2 cell | Just another name for a geohash cell | A cell from Google's S2 library, which projects the sphere onto a cube face and orders cells along a Hilbert curve for better locality than a Z-order curve |
| H3 | A square grid system like geohash, just from Uber | Uber's hexagonal hierarchical spatial index, using hexagonal cells specifically to give every cell exactly six equidistant neighbors |
| Haversine distance | Same thing as Euclidean distance on lat/lng | A formula computing great-circle distance between two points on a sphere, necessary because flat-plane distance formulas are inaccurate on curved earth surfaces at any meaningful scale |
| Hot cell | A rare, unpredictable edge case | A grid cell or shard that receives disproportionate query traffic due to real-world density (city centers, transit hubs); it's predictable and recurring, not an anomaly |
| Eventual consistency | The system is "broken" until it catches up | A consistency model where writes propagate to all read paths within a bounded (but nonzero) delay, chosen deliberately here to keep read latency decoupled from write load |
| Fanout query | A single lookup against a single index entry | A query pattern where one incoming request expands into multiple underlying lookups (e.g., a radius search touching 9 neighboring cells), which is the actual load the backend must be sized for |
| Bounding box | Equivalent to a radius search | A rectangular region used to over-fetch candidates before precise distance filtering; always larger than the circular area actually wanted, by roughly `4/π` in the simplest case |
| Change stream | A polling mechanism | An ordered feed of write events (inserts/updates/deletes) emitted by a data store, consumed asynchronously by downstream index builders without requiring the writer to block |

## Further Reading

- [Uber Engineering — H3: Uber's Hexagonal Hierarchical Spatial Index](https://www.uber.com/blog/h3/) — the original write-up on why Uber built a hexagonal grid system instead of using square cells.
- [S2 Geometry Library documentation](https://s2geometry.io/) — official docs for Google's S2 library, including the cube-projection and Hilbert-curve cell ordering referenced in this lesson.
- [MongoDB Manual — Geospatial Queries](https://www.mongodb.com/docs/manual/geospatial-queries/) — reference for `2dsphere` indexes and `$near`/`$geoWithin` query semantics.
- [Redis Documentation — Geospatial commands](https://redis.io/docs/latest/develop/data-types/geospatial/) — shows `GEOADD`/`GEOSEARCH` as a production example of geohash-backed sorted-set indexing.
- [Elastic — Geohash grid aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-geohashgrid-aggregation.html) — official docs on using geohash prefixes for map clustering, not just radius search.
- [Wikipedia — Geohash](https://en.wikipedia.org/wiki/Geohash) — a clear reference for the base32 encoding and bit-interleaving mechanics behind the geohash algorithm.
