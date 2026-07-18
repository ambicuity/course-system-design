# Google Maps

## The Problem

You've been asked to design a system that lets a few hundred million people see a map of the world on their phone, find a business by name or category, and get turn-by-turn directions with an arrival time that stays honest as traffic shifts underneath them. Said out loud, that's three products wearing a trench coat: a tile-serving image CDN, a search engine over places, and a routing engine over a graph. That's the first thing worth noticing — "Google Maps" is not one system, it's three systems sharing a map database and a brand.

The genuine difficulty isn't rendering a map — static tiles are a weekend project. The difficulty is that the underlying data (roads, business hours, live congestion, a bridge that closed yesterday) changes continuously while billions of reads assume it's stable enough to answer in well under a second. The "database" here is a snapshot of physical reality that's always slightly stale, read volume dwarfs anything a naive per-request computation could serve, and the correctness bar is unusually harsh: a wrong ETA annoys someone, but a router that sends a truck down a one-way street the wrong way, or a geocoder that resolves an address to the wrong city, causes real harm.

The second thing worth noticing is the central tension: precomputation versus freshness. Rendering the world's roads as tiles is expensive, so you want to precompute and cache aggressively — but traffic changes every few seconds, so you can't precompute the thing users actually want (an ETA) without folding live signals in at query time. Good designs separate "things that change slowly" (road geometry, tile pyramids, place metadata) from "things that change constantly" (live speeds, ETAs) and give each its own data path, rather than forcing one pipeline to do both jobs badly.

## Requirements and Scope

**Functional requirements**

- Pan and zoom a map, seeing roads, buildings, water, and labels smoothly from world view (zoom 0) down to street level (zoom ~19-20).
- Search for a place by name, category ("coffee near me"), or free-text address and get ranked, disambiguated results (geocoding).
- Given a latitude/longitude, return the nearest address or place (reverse geocoding) — heavily used by GPS-based apps.
- Request a route between two or more points, get turn-by-turn directions, and see an ETA reflecting current traffic.
- Re-route live as the user drives, adjusting for new congestion or a missed turn.

**Nonfunctional requirements** (all numbers below are mine, invented for this lesson)

- Tile fetch: p99 under 100 ms from a nearby CDN edge — a map that stutters while panning feels broken.
- Route computation: p99 under 300 ms for trips under ~50 km, since it sits in the critical path of "I want to leave now."
- Geocoding: p99 under 150 ms.
- Availability: 99.95% for all read paths — people rely on this to not miss flights.
- Freshness: live traffic folded into ETAs within roughly 60-90 seconds of being observed; map data (new roads, closures) refreshed daily-to-weekly, with urgent closures pushed through a faster incident channel.
- Scale target for this lesson: 700M monthly active users, 120M daily active users, 3 sessions/day, roughly 40 tile requests, 1 search, and a 30% chance of a route request per session.

**Scoping questions worth asking**

- Are we designing map *authoring* (how road geometry enters the system) or just serving? (This lesson scopes to serving, with a light touch on ingestion.)
- Raster tiles (pre-rendered images) or vector tiles (client-rendered geometry)? This changes storage math and client CPU/battery trade-offs substantially.
- Driving only, or also walking/biking/transit? Transit routing needs schedules and headways — a different graph model, out of scope here.
- Offline maps (download a region, route without connectivity)? That reshapes the client architecture.
- Single country or global? Global forces partitioned road graphs and cross-border routing — one of the harder parts of this design.

## Back-of-the-Envelope

**Worked example: tile request QPS.**
120M DAU × 3 sessions/day × 40 tiles/session = 14.4 billion tile requests/day.
14.4e9 / 86,400 s ≈ 166,700 req/s average. Map traffic peaks around commute windows, so plan for roughly 4-5× average: ~700,000-800,000 req/s at peak. That number alone tells you tiles must be served almost entirely from CDN/edge cache — no origin fleet is sized to absorb 700K QPS of dynamic computation.

**Worked example: search and routing QPS.**
Geocoding: 120M DAU × 1 search/day = 120M/day → 120,000,000 / 86,400 ≈ 1,390 QPS average, ~5,500 QPS peak.
Routing: 120M DAU × 0.3 requests/day = 36M/day → 36,000,000 / 86,400 ≈ 417 QPS average, ~1,700-2,000 QPS peak. Routing is far lower volume than tiles but far more compute-expensive per request, which is why it gets its own dedicated fleet rather than sharing infrastructure with tile serving.

**Worked example: tile pyramid storage.**
Assume vector tiles averaging 25 KB compressed (a reasonable blend of dense downtown and sparse rural tiles). At zoom `z` the world is a 2^z × 2^z grid.
At z20: 2^20 × 2^20 ≈ 1.1 × 10^12 possible tiles; only ~15% of the globe is land with meaningful detail, so the effective count is ≈ 1.65 × 10^11 tiles — already too large to store naively.
This forces the key design decision: you cannot precompute every tile at every zoom for the whole planet. High zooms (16-20) render on demand from a live geometry index for the tiny fraction anyone actually requests; only low-to-mid zooms (0-14) get fully precomputed. Storage for z0-14: Σ(2^z)² for z=0..14 ≈ 4^15/3 ≈ 3.6 × 10^8 tiles × 25 KB ≈ 9 TB — entirely tractable to keep warm across a CDN footprint.

**Worked example: bandwidth.**
700,000 tile req/s × 25 KB ≈ 17.5 GB/s ≈ 140 Gbps at global peak. Spread across ~30 major edge regions, that's under 5 Gbps per region — comfortably within normal CDN capacity, which is the entire point of pushing this to the edge instead of a central origin.

**Worked example: location-ingestion pipeline.**
If 60M of the 120M DAU are actively navigating at peak hours and each device pings every 5 seconds: 60,000,000 / 5 = 12,000,000 pings/second at absolute peak — three orders of magnitude larger than routing QPS, and the reason ingestion has to be a streaming aggregation pipeline rather than something that touches the routing graph directly per ping.

## High-Level Architecture

The system splits into three loosely coupled subsystems sharing a common map-data store: tile serving, geocoding/places, and routing+ETA. A CDN fronts the first, dedicated read-optimized indices back the second, and a graph service with a live-traffic overlay powers the third.

```mermaid
flowchart TD
    Client["Mobile / web client"]
    CDN["Tile CDN edge cache"]
    TileSvc["Tile rendering service"]
    GeoAPI["Geocoding API"]
    GeoIdx["Geocoding index"]
    RouteAPI["Routing API"]
    GraphSvc["Routing graph service"]
    TrafficSvc["Live traffic aggregator"]
    MapStore["Map data store"]
    Ingest["Location ingestion pipeline"]

    Client -->|"tile requests"| CDN
    CDN -->|"cache miss"| TileSvc
    TileSvc --> MapStore
    Client -->|"search query"| GeoAPI
    GeoAPI --> GeoIdx
    GeoIdx --> MapStore
    Client -->|"route request"| RouteAPI
    RouteAPI --> GraphSvc
    GraphSvc --> MapStore
    GraphSvc --> TrafficSvc
    Client -->|"location pings"| Ingest
    Ingest --> TrafficSvc
```

A client panning the map fires dozens of tile requests per second, nearly all absorbed by the CDN edge since tiles for popular regions are hot and shared across every user viewing the same city. A cache miss falls through to the tile rendering service, which serves a precomputed tile or renders one on demand at high zoom.

A search request goes to the geocoding API, which queries a purpose-built index — not the tile renderer's store, since the access pattern differs completely (fuzzy text matching plus geographic ranking, versus spatial range reads for tiles).

A routing request asks the graph service for a shortest path under current conditions. The graph service doesn't recompute traffic per request; it reads current edge weights from the live traffic aggregator, fed continuously by the ingestion pipeline consuming pings from navigating devices. This is the one genuinely real-time write path feeding a real-time read path, and it's where most of the design budget belongs.

The map store — road geometry, addresses, POIs — updates via an offline pipeline on a much slower cadence, pushed to all three subsystems as new immutable data versions.

## Deep Dives

### Three subsystems, one shared substrate

Tiles want massive fan-out, cacheable reads; geocoding wants fuzzy ranked text search; routing wants graph traversal with live-mutable edge weights. Different access patterns want different storage engines, and coupling them means a routing spike (a stadium event snarling traffic) can't take down tile serving for everyone else. The only legitimate shared piece is the underlying map data — road centerlines, POI records, boundaries — modeled as its own versioned store each subsystem consumes independently, not a shared mutable database all three write to.

### Map tiles: the zoom pyramid and the CDN

A tile is a fixed-size square (256×256 or 512×512 px for raster; an equivalent bounding box of geometry for vector) addressed by `(z, x, y)` — zoom, column, row — under the standard Web Mercator scheme where zoom `z` divides the world into a 2^z × 2^z grid.

```mermaid
flowchart LR
    Z0["Zoom 0: 1 tile, whole world"]
    Z5["Zoom 5: 1024 tiles, country view"]
    Z12["Zoom 12: ~16.7M tiles, city view"]
    Z18["Zoom 18+: on-demand render, street view"]
    Z0 --> Z5 --> Z12 --> Z18
```

Low zooms have few tiles and near-universal demand (zoom 0-6 is a handful of tiles, hit constantly) — ideal for aggressive precomputation and long CDN TTLs. High zooms have astronomically many possible tiles but each is requested by a tiny population (people currently looking at that exact block), so precomputing them globally wastes storage on tiles nobody fetches. The practical split: fully precompute zoom 0-13ish, render on demand (shorter-lived cache) for zoom 14+, keyed off a live spatial index rather than a giant flat tile store.

Client fetch pattern: the client computes which tiles cover the viewport plus a prefetch margin, requests them in parallel (typically 15-30 in-flight), and the CDN serves from a cache keyed by `(z, x, y, style, data-version)`. That `data-version` component matters — bumping it on a map-data update lets old and new tiles coexist instead of invalidating the whole CDN at once.

**Worked example, vector tiles specifically:** a vector tile ships geometry (road centerlines, building footprints) plus a small style-independent payload, rasterized client-side at render time. One tile then serves every visual style (day/night/satellite) without separate storage per style — a 4-5× storage reduction versus raster tiles, which need a distinct rendered image per style and often per zoom increment. That's why most modern map clients favor vector tiles: the storage math and instant-restyle property both win, at the cost of pushing render CPU/battery load onto the device.

### Geocoding and reverse geocoding

Geocoding (text → coordinates) and reverse geocoding (coordinates → nearest address) are different enough problems to warrant different indices behind the same API.

Forward geocoding needs tokenized, typo-tolerant text matching over addresses and place names, joined with relevance ranking so a nearby result outranks one 3,000 km away. This is a search-engine problem (inverted index + geographic filtering), not a database scan:

```
-- doesn't scale to ~1,400 QPS average / ~5,500 peak:
SELECT * FROM addresses
WHERE full_address ILIKE '%1200 main%'
ORDER BY ST_Distance(location, :user_point)
LIMIT 10;
```

Instead: an inverted text index (tokens → candidate IDs) intersected with a geospatial index (a quadtree, or an S2/H3-style cell hierarchy) narrows candidates to the user's region before ranking runs, so expensive scoring touches a few hundred candidates instead of the whole corpus.

Reverse geocoding is purely geometric: given a lat/lng, find the containing region and nearest address point. A hierarchical cell system (S2, H3) computes the query point's cell ID in O(1) and looks up pre-indexed features in that cell and its neighbors — cell IDs beat naive R-trees at this scale because they're plain integers you can shard and cache on, turning "find nearby things" into key lookups instead of a tree descent.

### Routing: the road network as a graph, partitioned

Model roads as a directed graph: intersections are nodes, segments are directed edges (directional because one-ways and turn restrictions are), each edge carrying a base free-flow traversal weight plus turn-restriction metadata at nodes.

At global scale this graph has hundreds of millions of nodes and edges — too large for one machine's memory per query, and a naive Dijkstra over the whole thing would blow the 300 ms budget badly. Two techniques address this:

1. **Partition into routing tiles**, spatially (often along the same cell hierarchy used for reverse geocoding), small enough to fit in memory per routing node, with explicit **border nodes** marking where a tile's roads connect to neighbors.
2. **Precompute shortcuts (contraction hierarchies)** within each partition: contract "unimportant" nodes (a residential side street) and replace them with direct shortcut edges between "important" nodes (highway ramps), so a live query mostly hops across high-importance shortcuts and only descends to local streets near origin and destination. This is the same intuition as A* with a good heuristic, taken further by precomputing the hierarchy once, offline, instead of re-deriving search order per query.

```mermaid
flowchart LR
    A["Origin node"] --> B["Local road segment"]
    B --> C["Border node: tile edge"]
    C --> D["Shortcut hop (contracted path)"]
    D --> E["Border node: dest tile"]
    E --> F["Local road segment"]
    F --> G["Destination node"]
```

**Cross-partition stitching:** for a route crossing tile boundaries (nearly all non-trivial routes do), the service resolves a coarse path across border nodes first, then fills in within-tile detail at each end — like planning a long flight by picking airports first, then local transport at each end. Get border-node metadata wrong (a turn restriction valid only from one direction) and you get plausible-looking but illegal routes; this is the trickiest correctness area in routing.

### ETA with live traffic

Three stages: ingest, aggregate, apply.

**Ingestion.** Navigating devices report `(device_id_hashed, lat, lng, speed, heading, timestamp)` periodically. At 60M concurrent devices and a 5-second interval, that's ~12M pings/second at peak — too many to mutate a shared graph store directly. Pings publish to a streaming pipeline partitioned by geographic cell, so a city's pings land on one consumer shard.

```mermaid
sequenceDiagram
    participant D as Device
    participant I as Ingestion pipeline
    participant A as Segment aggregator
    participant G as Graph service
    D->>I: location ping every 5s
    I->>A: batched pings by geo cell
    A->>A: map-match pings to road segments
    A->>A: compute rolling avg speed per segment
    A->>G: publish updated segment speeds
    G->>G: apply overlay to edge weights
```

**Aggregation.** Raw pings are noisy (GPS drift, a parked car) and unattached to a segment, so the aggregator map-matches each ping (heading, speed, proximity to known geometry) then computes a rolling average speed per segment over a short window (trailing ~2 minutes, refreshed every 15-30 seconds) — a windowed group-by turning a firehose of noisy points into a clean, low-cardinality signal, since there are far fewer segments than devices.

**Incorporating into edge weights.** The graph service doesn't rebuild contraction hierarchies live — that's expensive, offline precomputation. Instead it maintains a fast-changing overlay of speed multipliers per segment, applied atop static edge weights at query time. A segment with a 40-second free-flow time whose current speed implies 90 seconds gets scaled accordingly for any query touching it over the next 15-90 seconds, until the next window refreshes it. Static structure precomputed rarely, dynamic weights refreshed constantly, applied as a multiplicative overlay rather than baked in — that separation is what makes sub-100-second freshness compatible with sub-300ms latency.

### Update pipeline for map data

Road geometry, address ranges, and POIs change far more slowly than traffic but still need a path in that doesn't require a redeploy. An offline batch pipeline ingests imagery changes, government feeds, and user-submitted edits, runs validation and conflation (merging multiple sources' claims about the same segment) plus review for high-confidence changes, then publishes a new immutable, versioned snapshot. Each subsystem subscribes and does a blue-green cutover — loading the new version fully before switching reads — so a bad ingest never partially corrupts a live index mid-query. Urgent changes (a closed bridge, a disaster) get a faster incident channel overlaying a targeted correction without waiting for the next rebuild.

### Scale math for location ingestion, sanity-checked

Check the 12M pings/second peak against the aggregation output rate — that ratio is why this architecture works. There are a few hundred million road segments worldwide, but only a fraction (say 8 million) carry meaningful traffic at any moment. One updated speed per active segment per 15-second window: 8,000,000 / 15 ≈ 533,000 updates/second into the overlay — roughly 20× smaller than the raw ping rate. That reduction is the point of the aggregation tier: lossy compression from noisy per-device firehose to clean per-segment signal, letting the graph service hold live weights in memory and serve 300ms-budget queries against them.

## Trade-offs

| Approach | Latency | Complexity | Storage/Cost | Freshness | Ops burden |
|---|---|---|---|---|---|
| Raster tiles, precompute all zooms | Excellent (cache hit) | Low | Very high (image per zoom × style) | Poor (re-render on any change) | Low once built |
| Vector tiles, precompute low zoom + render-on-demand high zoom | Very good | Medium-high | Much lower (one payload, GPU styles it) | Good | Medium |
| Naive Dijkstra over full global graph | Poor (seconds) | Low to implement, doesn't scale | Low storage, high compute per query | N/A | High, hard to size |
| Partitioned graph + contraction hierarchies | Excellent (ms) | High (precompute, border stitching) | Medium (extra shortcut edges) | Good, with overlay | Medium-high |
| Bake live traffic into hierarchy directly | Excellent in theory | Very high, arguably infeasible | High rebuild cost per change | Excellent in theory, unusable in practice | Very high |
| Traffic as multiplicative overlay on static edges | Excellent | Medium | Low (overlay is small) | Good, matches aggregation window | Medium |
| Strong global consistency for map reads | Poor under latency/partition | High coordination cost | N/A | N/A | High |
| Eventually consistent, versioned snapshots | Excellent | Medium | Low | Good enough (data changes slowly) | Low-medium |

The recurring theme: "obviously more correct" options (bake traffic into the hierarchy, keep map reads strongly consistent globally) get rejected because their update rate doesn't match their rebuild cost, not because they're wrong in principle. Ask how often each kind of data changes and how expensive making that change visible is, then route it to the tier — precomputed, streaming overlay, or on-demand — whose cost profile matches.

## Failure Modes and Pitfalls

- **"Just precompute everything" tile storage.** Skipping the pyramid math and proposing full z0-z20 precomputation is off by 2-3 orders of magnitude versus render-on-demand at high zoom.
- **Undirected graphs or missing turn restrictions.** Routes the wrong way down a one-way street, or through an illegal turn — the single most common routing correctness bug.
- **Rewriting the hierarchy per traffic update.** Sounds correct, is operationally infeasible; the overlay pattern exists to avoid exactly this.
- **Border-node stitching bugs.** Off-by-one errors at tile boundaries produce routes fine within a city but subtly wrong at the crossing point.
- **Map-matching failures near parallel roads.** A ping near a highway can match onto a frontage road, silently corrupting that segment's speed — fixed by weighting heading and trajectory, not just distance.
- **Cache stampede on data-version bumps.** Invalidating the whole CDN atomically instead of versioning the cache key causes a thundering-herd refetch.
- **Ignoring cold, low-signal regions.** Sparse rural areas often have no live ping data; state the free-flow fallback explicitly rather than treating noise as confident.
- **Treating reverse geocoding as "geocoding backwards."** It's a different index (point lookup vs. text search); one code path serves neither well.

## Real-World Systems

Google's public engineering material describes S2 geometry — an open-sourced hierarchical cell-indexing scheme dividing Earth's surface into cells on a cube-projected sphere — as a backbone for large-scale geospatial indexing. Hierarchical cell indices generally (S2 at Google, H3 at Uber, both open source) are now a standard building block industry-wide for "find things near this point" queries.

OpenStreetMap and its ecosystem (Mapbox, MapLibre, assorted open tile servers) are useful references for vector tiles specifically: the Mapbox Vector Tile specification is open and documented, a concrete way to see what actually goes into a tile payload.

Uber has published engineering posts on H3 and on its dispatch/ETA systems — relevant because dispatch-ETA overlaps heavily with the routing/ETA subsystem here, even though ride-hailing isn't map-tile serving.

Traffic-data vendors like HERE and TomTom, which grew out of older in-car navigation and fleet businesses, have public material on probe-data aggregation; turning GPS pings into segment speed estimates predates smartphone mapping and traces back to commercial telematics.

Contraction hierarchies come from published academic routing research (Geisberger, Sanders, Schultes, Delling, mid-to-late 2000s), not any single company's invention — most production routing engines, commercial and open-source (OSRM, GraphHopper) alike, implement some variant of it or a related speedup technique (ALT, arc flags, hub labeling).

## Interview Q&A

**Q: Why not one database for tiles, places, and routing?**
Access patterns differ fundamentally — cacheable spatial reads, fuzzy ranked text search, graph traversal with mutable live weights. One engine serving all three means mediocre indices for at least two, and couples failure domains that should be independent.

**Q: A road just closed due to an accident — how does that reach the system before the next data-pipeline run?**
Through a fast incident channel separate from the slow authoring pipeline: a targeted override marking edges blocked or heavily penalized, applied atop both the static graph and the traffic overlay, propagated within seconds instead of waiting for the next snapshot.

**Q: ETAs run 20% optimistic during rush hour — where do you look?**
First the aggregation window size — too long a window lags a fast-worsening rush hour. Second, map-matching accuracy on the corridor — low speeds often trace to pings matched onto a faster parallel road. Third, whether the overlay multiplier applies to every edge on the route, not just the endpoints.

**Q: How do you keep tile storage from growing unbounded as detail increases over time?**
Cap what's precomputed to low-to-mid zoom, render high zoom on demand, and use short TTLs plus LRU eviction at the CDN for that on-demand tier so cold tiles don't accumulate as permanent storage.

**Q: What happens routing across an ocean or to an island with no road connectivity?**
The graph service recognizes disconnected components and fails gracefully with a clear "no route," or, for known cases, models a ferry as a special scheduled edge rather than pretending it's an ordinary road.

**Q: How would you cut the 12M pings/second load without losing accuracy?**
Adaptive ping intervals: back off frequency where local segment confidence is already high from other devices, and report often only in low-density areas or when speed/heading shifts sharply (a proxy for entering congestion).

**Q: Why contraction hierarchies instead of plain A* every time?**
A* still explores a meaningful fraction of the live graph per query — too slow at global scale and high QPS. Contraction hierarchies do the expensive "what matters" work once, offline, so live queries mostly look up precomputed shortcuts instead of computing paths from scratch.

**Q: How do you validate a new map-data snapshot doesn't introduce routing errors before going live?**
Run automated route-diff tests against known-good historical routes (distance/time/turn-count deltas against thresholds), plus checks for common regressions (one-way flips, missing turn restrictions), before the blue-green cutover — not after.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Tile pyramid | A single tileset that scales automatically | A discrete set of tile layers, one per zoom level, each its own 2^z × 2^z grid; higher zooms aren't derived on the fly from lower ones, they're separately stored or rendered |
| Vector tile | A vector image format like SVG | A binary payload (commonly MVT) encoding geometry and attributes for a tile's area, rasterized client-side at render time, not a pre-rendered image |
| Geocoding | Any lookup involving a map | Resolving free-text (an address, a place name) to a geographic coordinate |
| Reverse geocoding | The same operation run backwards through the same index | A distinct operation resolving a coordinate to the nearest address/place, typically served by a different spatial index than forward geocoding |
| Contraction hierarchy | A caching layer on top of Dijkstra | A precomputed graph augmentation removing "unimportant" nodes and adding shortcut edges, so shortest-path queries skip most of the original graph |
| Border node | An arbitrary tile boundary marker | A node in a partitioned routing graph with edges crossing into a neighboring partition, used to stitch cross-partition routes together |
| S2 / H3 cell | A grid used only for display | A hierarchical spatial index assigning every point on Earth's surface an integer cell ID at a chosen resolution, enabling proximity queries via key range lookups rather than tree traversal |
| Map matching | GPS is already accurate enough not to need this | Snapping a noisy GPS ping to the most probable actual road segment, using heading, speed, and known geometry |
| Edge weight overlay | The same thing as recomputing the graph | A separate, frequently-updated structure (e.g., a segment-speed multiplier) applied at query time atop a rarely-recomputed static graph, avoiding rebuilds for live conditions |
| Data version / snapshot | Map data is updated in place | An immutable, versioned copy of map data that downstream services cut over to atomically, letting old and new coexist during rollout |

## Further Reading

- [Google S2 Geometry Library](https://s2geometry.io/) — the open-source hierarchical spherical cell indexing library underlying much large-scale geospatial proximity indexing.
- [Uber Engineering: H3 — Uber's Hexagonal Hierarchical Spatial Index](https://www.uber.com/blog/h3/) — a clear public writeup of a hex cell hierarchy for ETA and spatial aggregation, closely analogous to the segment-aggregation problem here.
- [Mapbox Vector Tile Specification](https://github.com/mapbox/vector-tile-spec) — the open, documented binary tile format widely used across the vector-tile ecosystem.
- [OSRM: Open Source Routing Machine documentation](https://project-osrm.org/) — a real routing engine implementing contraction-hierarchy-style speedups over OpenStreetMap data end to end.
- [GraphHopper documentation](https://docs.graphhopper.com/) — a second open-source routing engine with public docs on contraction-hierarchy and speed-mode preprocessing.
- Geisberger, Sanders, Schultes, Delling, "Contraction Hierarchies: Faster and Simpler Hierarchical Routing in Road Networks" (2008) — the original academic paper introducing the technique.
- [OpenStreetMap Wiki: Slippy Map Tilenames](https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames) — a plain public explanation of the z/x/y tile addressing scheme used by essentially every web map.
