# Nearby Friends

## The Problem

You're asked to build the feature behind the pulsing dots on a map: show a user where their friends currently are, refreshed in near real time, and notify them when a friend walks within some radius. It sounds like "find nearby restaurants" with people instead of businesses, and that resemblance is the trap. A restaurant's location is written once and read millions of times; you index it and cache it for weeks. A person's location changes every few seconds, is written by that same person's own phone, and must be *pushed*, not pulled, to every friend watching. You've moved from a read-heavy, static, one-directional problem to a write-heavy, volatile, bidirectional one, and most of the comfortable tricks from static proximity search stop applying.

The hard part is that two symmetric jobs run continuously in parallel: ingesting a firehose of small location updates from every active device, and fanning each update out to exactly the right small audience fast enough that "nearby" still means something on arrival. Get fan-out wrong and either your servers do broadcast work nobody asked for, or a friend's dot sits frozen three blocks from where they actually are. Add a phone battery that drains in an afternoon if you poll GPS carelessly, location data that is among the most sensitive a person can leak, and a friend graph that's wildly skewed — some accounts have four friends, some have four thousand — and you have a problem that looks like a CRUD app from the outside and behaves like a real-time distributed system underneath.

This lesson treats Nearby Friends as a live-presence system first and a geo-query system second, because presence and fan-out is where the real engineering risk lives. We build requirements, do the estimation work, lay out an architecture around WebSocket gateways, an in-memory location cache, and per-user pub/sub, then spend the deep dives on what actually breaks: update-rate math, fan-out amplification for high-degree users, sharding pub/sub, and the mobile-side battery and privacy trade-offs a naive design ignores entirely.

## Requirements and Scope

**Functional requirements**

- A user sees each mutual friend's approximate current location as a marker on a map, for friends who have sharing turned on.
- Locations refresh automatically in the foreground — no manual pull-to-refresh.
- A user can toggle sharing globally, scope it to a subset of friends, or time-box it ("share for 3 hours").
- Distance to each friend is shown (e.g., "1.2 km away").
- Only mutual friends see each other; this is a presence layer on an existing social graph, not a discovery feature.

**Nonfunctional requirements, with concrete targets**

- **Scale**: 25 million daily active users, average 180 mutual friends (heavily skewed — most accounts far lower, some past 5,000).
- **Freshness**: a shown position should be no more than 5-7 seconds stale under normal conditions.
- **Latency**: update-to-render, phone A moves to phone B's map updates, under 2 seconds at p99 within a region.
- **Availability**: 99.9% for the live layer; brief staleness is tolerable, a full outage is not.
- **Consistency**: eventual consistency is fine and expected — a few seconds of lag never violates the product contract.
- **Privacy/ephemerality**: no long-term retention of precise coordinates by default; disabling sharing should stop visibility within seconds, not minutes.

**Scoping questions worth asking**

- A dedicated surface, or a layer on an existing map/social product with a real friend graph already available?
- First-degree mutual friends only, or also friend-of-friend visibility?
- Foreground-only, or background updates too (a much harder battery and OS-permission story)?
- Precise (meters) or coarse (neighborhood-level) location — this changes both privacy posture and indexing strategy?
- Is a location history/breadcrumb feature in scope, or strictly "where are they right now" (this lesson's scope)?

## Back-of-the-Envelope

**Worked example: update ingestion rate.** Assume 25 million DAU, 40% sharing at peak: 10 million concurrently live users, each pushing an update every 5 seconds.

```
10,000,000 live users / 5 sec per update = 2,000,000 updates/sec at peak
```

A more conservative peak-concurrency assumption — 20% of DAU actively foregrounded and sharing — gives a lower bound:

```
25,000,000 × 0.20 = 5,000,000 concurrent live users
5,000,000 / 5 sec = 1,000,000 updates/sec
```

We carry the 10-million-live-user, 2,000,000-updates/sec scenario forward through the rest of this lesson's math — storage, fan-out, connection count, and the churny-audience example below all size against that same population, so the numbers compose instead of mixing two different denominators. The 5M/1M figure is worth keeping in your pocket as a sanity-check lower bound, but it's a separate scenario, not an input to blend with the others. Either way, this rate rules out "write every update to a relational table" as a serious option.

**Storage — latest-only, never history.** One record per user, `(lat, lng, timestamp, accuracy)`, roughly 60 bytes packed. For 10 million live users:

```
10,000,000 × 60 bytes ≈ 600 MB
```

That fits comfortably in memory on a modest Redis cluster — the core reason this design leans on an in-memory cache rather than disk for the hot path. Keeping one day of history at one sample per 5 seconds would instead cost:

```
10,000,000 users × (86,400 / 5) samples/day × 60 bytes ≈ 10.4 TB/day
```

— which is why these systems default to overwrite-in-place for current position and treat history as a separate, explicitly opt-in feature.

**Fan-out bandwidth.** With 180 average mutual friends and roughly a third simultaneously active (~60 active viewing edges per user):

```
2,000,000 updates/sec × 60 average fan-out ≈ 120,000,000 push messages/sec
```

Fan-out amplifies raw ingestion by roughly the average friend-graph degree, and that multiplier drives most of the architectural decisions below, especially sharding and the many-friends problem.

**Connection count.** 10 million live users each hold one persistent WebSocket. At ~10-20 KB per idle connection, one server handling 50,000 connections needs 500 MB-1 GB of connection state alone — meaning roughly 200 gateway instances purely from connection-count math, before a single byte of location data moves.

## High-Level Architecture

Mobile clients hold a persistent connection to a stateless gateway tier, location writes land in a fast in-memory cache, and a pub/sub layer pushes changes to whichever gateways hold the relevant viewers' connections.

```mermaid
flowchart LR
    A["Mobile client"] -->|"WebSocket"| B["Connection gateway tier"]
    B -->|"location update"| C["Location cache (Redis, TTL'd)"]
    C -->|"publish to owner's channel"| D["Pub/Sub broker (sharded)"]
    D -->|"fan-out to subscribed gateways"| B
    B -->|"push to friend's socket"| E["Friend's mobile client"]
    B -->|"friend-graph + prefs lookup"| F["Social graph service"]
    C -->|"async snapshot, optional"| G["Cold storage (history)"]
```

A phone opens a long-lived WebSocket to any gateway (the tier is stateless and load-balanced) and periodically sends a location delta. The gateway writes it into a shared cache keyed by user ID with a short TTL, so a force-quit client still "disappears" automatically instead of leaving a stale, wrong dot behind. The gateway then publishes on that user's dedicated pub/sub channel. Every gateway currently holding a connection for one of that user's friends is subscribed to the channel, receives the event, and pushes it down the matching WebSocket. The social graph service (cached) determines whose channels a connection should subscribe to, and enforces mutual-friendship and sharing checks before any location leaves the server. Cold storage is optional and off the hot path — it exists only if a product decision adds history, and it must never gate live-path latency.

Two properties matter most: the cache, not a database, is the source of truth for "current location," and pub/sub — not polling — is what makes fan-out replace a per-friend re-query.

## Deep Dives

### Static proximity vs. live presence: why the read/write shape flips

"Nearby coffee shops" is dominated by reads against effectively static writes — an address changes maybe once a year, so you build a spatial index once and serve it with long-lived caches. Nearby Friends inverts this: every participant is simultaneously a writer (their own location, every few seconds) and a read target (friends are effectively polling their position continuously). There's no "write once, read forever" asset — the freshest value is the only valuable one, hence TTLs measured in seconds and writes, not reads, as the primary scaling concern.

The other structural difference is directionality: a restaurant search is unidirectional (query, answer, done); Nearby Friends is bidirectional and continuous — A's write is B's read in real time, and the roles swap as both move. That's why pub/sub, not request/response, is the natural shape: you're modeling a stream of state changes reaching a small, dynamic audience with minimal delay, not a slowly changing index.

### Worked example: update rate under a churny audience

Real clients adapt update frequency to movement — a phone sitting on a desk shouldn't report the same coordinate every 5 seconds. Suppose the client uses 5 seconds while actively moving (via accelerometer/speed) and 30 seconds while stationary. If 30% of live users are moving and 70% stationary at any moment, for the same 10 million concurrently live users used above:

```
Moving:     10,000,000 × 0.30 / 5  sec = 600,000 updates/sec
Stationary: 10,000,000 × 0.70 / 30 sec ≈ 233,333 updates/sec
Total:      ≈ 833,333 updates/sec
```

Compared against the flat 5-second-interval baseline for that same population — 10,000,000 / 5 = 2,000,000 updates/sec, the figure carried forward from the Back-of-the-Envelope section — that's a reduction of roughly 58% (833,333 / 2,000,000 ≈ 0.42). That's a substantial cut for a purely client-side change, not a marginal one, and it compounds: roughly 58% fewer cache writes, 58% fewer publishes, and about 58% less fan-out traffic, on top of the battery life saved by polling less aggressively while stationary. Worth actually computing in a design review rather than hand-waving "adaptive polling helps."

### Architecture of the live layer: gateways, cache, and per-user channels

Three components carry the design weight. **Connection gateways** hold the long-lived WebSocket (or a long-poll fallback on constrained networks) per client. They're stateless with respect to location — all they own is "which user, which channels" — so the tier scales horizontally and a reconnect after a network blip needs no special handoff.

**The location cache** stores one record per user: latest coordinate, timestamp, accuracy, with a TTL slightly longer than the expected update interval (e.g., 45s against a 30s worst case), so a disconnect is detected automatically instead of requiring an explicit "going offline" message that might never arrive.

**Per-user pub/sub channels** (`loc:{userId}`) are the fan-out mechanism. When A updates, the gateway publishes to `loc:A`. Every gateway holding a connection for one of A's friends subscribed that connection to `loc:A` at connect time (after checking mutual friendship and sharing prefs) and simply forwards whatever arrives to the socket. Fan-out cost is paid once per publish by the pub/sub layer, not once per friend by application code re-querying anything.

The two flows that matter — writing an update, and delivering it to a friend:

```mermaid
sequenceDiagram
    participant P as Phone A
    participant G as Gateway
    participant Cache as Location cache
    participant PS as Pub/Sub
    P->>G: location delta (lat, lng, ts)
    G->>Cache: SET loc:A with TTL
    Cache-->>G: ack
    G->>PS: PUBLISH loc:A payload
```

```mermaid
sequenceDiagram
    participant PS as Pub/Sub
    participant G2 as Gateway holding friend B
    participant B as Phone B
    PS->>G2: message on loc:A
    G2->>G2: recheck B still subscribed, sharing valid
    G2->>B: push location update for A
```

That recheck matters: subscription happens at connect time from a snapshot of the friend graph and sharing settings, but both can change mid-session, so the gateway validates before forwarding rather than trusting a stale subscription. That single check is what makes "I turned sharing off" take effect within one message cycle instead of waiting for reconnect.

### Filtering by distance and the friend-of-friend question

Getting updates to the right subscribers doesn't by itself filter to "friends who are actually nearby." Distance filtering is cheap once both coordinates exist: compute haversine distance and compare to a threshold, either client-side (send all friends, let the client render/sort) or server-side (only push updates for friends currently within radius, recomputed as the viewer moves too). Server-side filtering trades a little extra compute for real bandwidth savings when radii are tight — no point shipping a friend's location when they're 400 km away.

Friend-of-friend proximity is a heavier, different query: walking the graph two hops live is expensive, and unrestricted FoF sets can explode into the tens of thousands for well-connected accounts. The pragmatic move is precomputing a bounded second-degree candidate set per user, refreshed on graph changes, and applying distance filtering only against that cached set. The real-time layer should only ever receive a small, pre-vetted list of user IDs to subscribe to — FoF traversal itself should never sit on the hot path.

### Fan-out at scale: sharding pub/sub and the many-friends problem

**Worked example: the super-connector case.** A small fraction of accounts (event organizers, large group hubs) sit at 5,000+ mutual friends sharing simultaneously, say during a large meetup. At a 5-second interval:

```
5,000 friends × (1 update / 5 sec) = 1,000 fan-out pushes/sec from this one account
```

Not catastrophic alone, but a single user's channel can dominate a pub/sub shard's publish volume if partitioning ignores this skew, and connect-time subscribe/unsubscribe churn can spike whenever a high-degree user's friend list is iterated. The mitigation is twofold: shard channels by a hash of user ID (not by anything correlated with graph size, or several high-degree accounts land on one shard together) so no broker absorbs disproportionate load; and rate-limit high-degree accounts specifically — a user with 1,000+ active viewers moves to a 10-15 second minimum interval, trading a little freshness for a large cut in aggregate fan-out, since marginal freshness value is low once a friend list is that large.

Routing needs a directory too: a gateway must know which broker shard owns `loc:{userId}` (typically `hash(userId) % shardCount`, consistent hashing if shard count changes) and hold a live connection to that shard. Fan-out doesn't scale by adding gateways alone — it scales by partitioning the publish side so no single broker becomes the bottleneck for a graph that is naturally, unavoidably skewed.

### Battery, precision, and privacy: constraints that live off the server

A meaningful share of the real engineering here happens client-side, because continuous high-accuracy GPS is one of the most battery-expensive things a phone does. Production systems use tiered accuracy — falling back to coarser cell/Wi-Fi positioning (tens to hundreds of meters) when backgrounded or stationary — combined with the motion-based adaptive polling above. This directly trades against freshness: a coarser fallback means a dot may lag or jump, and the UI should communicate that with an accuracy radius rather than pretending every position is exact.

Privacy and ephemerality aren't a bolt-on — they're load-bearing. Because the TTL-based cache expires a stopped-sharing user's visibility within one TTL window even if a client disable message is lost, ephemerality mostly falls out of the architecture rather than needing separate cleanup jobs. What does require explicit design: enforcing mutual-friendship and per-friend sharing checks at every hop where data could leak (subscribe time *and* forward time, per the sequence diagram above), never persisting precise coordinates beyond the TTL absent explicit opt-in history, and treating "who can see me" as an auditable setting, not an implicit consequence of the friend graph.

## Trade-offs

| Approach | Update latency | Complexity | Cost at scale | Consistency model | Ops burden |
|---|---|---|---|---|---|
| Client polling (pull every N sec) | Poor — bounded by interval, often 15-30s | Low | Low compute, wasteful bandwidth (most polls return "no change") | Weaker eventual consistency | Low — stateless REST, easy to reason about |
| WebSocket + per-user pub/sub (this lesson) | Good — sub-2s achievable | Medium-high | Moderate — persistent connections plus broker fan-out | Eventual, bounded by update interval | Medium — connection state, reconnects, shard rebalancing |
| Precomputed proximity grid (recomputed on a fixed cadence) | Poor-to-moderate — only as fresh as recompute cycle | Medium | Cheap if cadence is coarse (30-60s) | Deliberately stale between windows | Low-medium — batch job, easy to monitor |
| Peer-to-peer / on-device mesh | Excellent in range | High (NAT traversal, discovery, offline handling) | Very low server cost, high client complexity | No central guarantee at all | High — debugging distributed client bugs blind |

The pub/sub design earns its complexity by being the only option here that hits sub-2-second freshness without wasting bandwidth on empty polls or handing hard problems to an unreliable peer layer. The precomputed grid is reasonable if the product tolerates 30-60s staleness (a "friends in this city" feature rather than a live map) and is worth naming if an interviewer pushes on whether you need this much real-time machinery.

## Failure Modes and Pitfalls

- **No TTL, or one set too long.** A user who force-quits or loses connectivity leaves a stale, wrong dot on every friend's map for the whole window — the single most common real-world bug in live-location features, and it directly erodes trust.
- **Treating pub/sub as durable.** Most pub/sub systems (plain Redis Pub/Sub included) drop messages for momentarily disconnected subscribers with no replay. Design for "the next update will fix it" rather than assuming delivery guarantees you don't have.
- **Ignoring friend-graph skew.** A design tested only against "average user has 180 friends" passes every synthetic benchmark and then falls over the first time a 5,000-friend account goes live — usually during exactly the high-traffic event where it matters most.
- **Subscribing once at connect time, never re-validating.** Skip the forward-time recheck and an un-friend or sharing-disable mid-session keeps leaking location until reconnect — a privacy bug, not just a staleness one.
- **Battery regressions that show up as 1-star reviews, not server metrics.** Server dashboards look perfectly healthy while a client-side polling regression drains batteries for weeks before anyone traces it back.
- **Leading with a spatial index in an interview.** Quadtrees and geohashes matter for distance filtering and FoF, but leading with them signals you've pattern-matched this to "nearby restaurants" instead of recognizing that fan-out and freshness are the actual core problem.

## Real-World Systems

Facebook's Nearby Friends feature (public since around 2014) was one of the first mainstream versions of this product. Public engineering commentary from that era described this exact tension: updates were throttled and batched rather than streamed continuously to protect battery and server load, with a coarse "in this neighborhood" fallback rather than always showing exact coordinates.

Snap Map takes a visibly coarser default approach, clustering nearby friends into a single marker under high density rather than rendering every dot — as much a UX decision (a cluttered map is unusable) as a load-shedding one, since clustering shrinks marker count on the client without changing server update cadence.

Uber and Lyft solve an adjacent but distinct problem — driver position relative to a rider — and Uber's public work on H3, its hexagonal hierarchical geospatial index, is the most cited example of precomputed spatial indexing for proximity queries at scale. H3 is now a widely reused open-source building block for "which cells are near this cell," even though Uber's matching problem doesn't need a mutual-consent friend graph the way a social feature does.

Life360, built around family location sharing, has publicly discussed the operational cost of near-continuous background tracking, including tension with background-location restrictions both iOS and Android have tightened over the years for battery and privacy reasons. That's a useful public data point: the battery and precision trade-offs above are the central operating challenge for a company whose entire product is this feature, not a hypothetical concern.

## Interview Q&A

**Q: Why not just poll a REST endpoint every few seconds for friends' locations?**
Most polls return "nothing changed," wasting bandwidth and compute, and freshness is bounded by the poll interval regardless of how fast the underlying data changes. Push-based delivery over persistent connections and pub/sub sends updates only when something changed, hitting better freshness at lower aggregate cost past moderate scale.

**Q: How do you handle a user with 5,000 mutual friends without melting a pub/sub shard?**
Shard channels by a hash of user ID so high-degree accounts distribute across brokers instead of clustering, and cap update rate specifically for accounts above some viewer-count threshold — trading a little freshness for a large cut in fan-out volume, since marginal freshness value is low at that scale anyway.

**Q: What happens if the cache node holding a user's location fails?**
The record is lost, and that's acceptable — the next update, arriving within seconds under normal operation, repopulates it. That's exactly why this store deliberately doesn't need strong durability guarantees.

**Q: How do you avoid a user appearing "sharing" to one viewer and "not sharing" to another during a toggle?**
You don't fully prevent a brief window of that, and the product accepts it. The forward-time recheck converges every viewer to the new state within one push cycle, which is cheaper than coordinating a single globally consistent snapshot for data this short-lived.

**Q: Would you use Kafka instead of Redis pub/sub here?**
A durable log is a better fit when you need replay or ordered consumption over time — neither matters much for "current location," where a missed message is superseded within seconds anyway. A low-latency, at-most-once broker fits this access pattern better; reach for a durable log only if history or audit becomes a requirement.

**Q: How would friend-of-friend nearby search change the design?**
It shifts filtering from a small, known friend list to a potentially huge second-degree set, too expensive to traverse live. The practical answer is precomputing a bounded FoF candidate set out-of-band per user and handing the real-time layer only that short, pre-vetted list of channels.

**Q: How would you load-test the fan-out design to make sure the skew is actually handled?**
Build a synthetic graph matching real skew (a long tail of high-degree accounts, not a flat 180-friend average), target the shard hosting a simulated high-degree account, and watch per-shard publish latency and CPU rather than only cluster-wide averages, which hide exactly the single-shard hotspot this design tries to avoid.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Fan-out | Just sending a message to a list of people | Delivering one published event to potentially many independent subscribers; cost scales with recipient count, which is why high-degree accounts dominate fan-out load. |
| TTL (time-to-live) | A cache tuning detail, unrelated to correctness | An expiry duration after which a stored value is treated as gone; here it's a correctness mechanism that makes "user went offline" self-healing without an explicit disconnect signal. |
| Pub/Sub | A generic term for "sending messages between services" | A messaging pattern where publishers emit to named channels without knowing subscribers, decoupling producers from a fixed consumer list. |
| Eventual consistency | "The data is often wrong" | A model where reads may briefly reflect an older state than the latest write but converge given no further updates — fine here since a few seconds of lag never breaks the product contract. |
| Sharding (of pub/sub channels) | Only applies to databases | Partitioning channels across broker instances (typically by a hash of a channel key) so no single broker absorbs all traffic for every channel. |
| Geohash | A precise distance-measurement technique | Encoding a lat/lng pair into a string such that nearby points often share prefixes — useful for coarse spatial bucketing, not exact distance (haversine does that). |
| Friend-of-friend (FoF) | Just "a bigger friend list" | Second-degree graph connections not directly connected to the viewer — a set that can grow combinatorially large and is usually precomputed rather than traversed live. |
| Ephemerality | A privacy nice-to-have, separate from architecture | Data retained only as long as functionally necessary and then actively expiring; here it emerges from the TTL cache rather than a separate deletion job. |
| Connection gateway | Just a load balancer | A server tier that terminates long-lived client connections and mediates between them and the backend cache/pub/sub layers, stateless with respect to the data itself. |
| Accuracy radius | An error bar shown only for debugging | The reported uncertainty around a location fix, which should surface in the UI (a fuzzy circle around a dot) whenever positioning falls back to a coarser method than GPS. |

## Further Reading

- [Uber Engineering: H3 — A Hexagonal Hierarchical Geospatial Indexing System](https://www.uber.com/blog/h3/) — the canonical public writeup of a production spatial index, relevant to distance filtering and FoF.
- [Redis documentation: Pub/Sub](https://redis.io/docs/latest/develop/interact/pubsub/) — official reference for the messaging primitive behind the architecture above, including its at-most-once semantics.
- [Redis documentation: Keyspace notifications and expiration](https://redis.io/docs/latest/develop/use/keyspace-notifications/) — background on TTL-based expiry, central to the cache-based presence design.
- [RFC 6455: The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455) — the standard behind the persistent client connections this design depends on.
- [Google Android: location and sensors documentation](https://developer.android.com/develop/sensors-and-location/location) — official reference for adaptive-accuracy, battery-aware location APIs used in the mobile deep dive.
- [Apple Core Location framework documentation](https://developer.apple.com/documentation/corelocation) — the iOS-side equivalent, including background authorization models relevant to the privacy discussion.
