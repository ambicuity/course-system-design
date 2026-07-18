# Design A Rate Limiter

## The Problem

You've been asked to design a rate limiter: a component sitting in the request path that decides, for every incoming call, whether to let it through or reject it because the caller has exceeded an agreed budget of requests over some window of time. That's the one-sentence version. The hard version shows up the moment you try to make it fast, correct, and cheap at the same time.

This problem keeps showing up in interviews and in real postmortems because it looks like a counter with an `if` statement and turns out to be a distributed consistency problem wearing a counter's clothes. A single-process token bucket is a five-line implementation. The moment you have more than one application instance — which is every production system worth designing for — that counter has to live somewhere shared, and now you're dealing with network calls on the hot path, race conditions between concurrent increments, clock skew between counting windows, and the question of what happens to the whole system when the shared store itself is unreachable. Get the algorithm wrong and you either let a client hammer your backend or throttle legitimate bursts that should have been fine. Get the coordination wrong and you either double the effective limit or add synchronous latency to every single request just to ask "was that OK?"

There's also a product dimension that's easy to skip: a rate limiter is a promise to your API consumers, and the promise needs to be legible. A client that gets rejected needs to know why, how much quota is left, and when to retry — otherwise it retries immediately in a loop and turns your protective mechanism into a self-inflicted spike. Designing the limiter well means designing the contract around it, not just the counting logic.

## Requirements and Scope

**Functional requirements**

- Enforce a request quota per identity (API key, user ID, or IP) over a rolling or fixed window — e.g., 120 requests per minute per API key.
- Support layered rules per identity: a burst rule (20 requests/second) on top of a sustained rule (5,000 requests/hour).
- Support different limits per client tier — free tier at 60/min, paid tier at 1,200/min, internal services effectively unbounded.
- Return a clear rejection signal (HTTP 429) with enough metadata for a well-behaved client to back off correctly.
- Allow limits to be updated by an operator without redeploying the enforcement path.

**Nonfunctional requirements**

- The check must add well under 5 ms at p99 — it sits in front of every request, so its latency taxes all traffic.
- Sustain at least 300,000 rate-limit checks per second at peak across the fleet (see estimation below).
- Correctness under concurrency matters more than perfect precision: a client slipping a few requests over budget during a race is tolerable; 50x over-limit from a broken counter is not.
- The limiter must not itself become a single point of failure — a defined fail-open/fail-closed behavior, not an outage, when its shared store is down.
- Config changes should propagate to all enforcement points within seconds.

**Scoping questions worth asking**

- What's being limited — a global API, per-endpoint, per-user, or all three layered together?
- Does precision matter (never allow one request over budget), or is "approximately correct, cheap, fast" fine?
- Do we need a globally consistent counter across regions, or is per-region enforcement with some slack acceptable?
- What happens to a rejected request — hard reject, or gradual shedding?
- Who administers limits, and how often do they change relative to how often the system is read?

## Back-of-the-Envelope

Scenario: an API platform with 80,000 registered API keys, serving direct integrations and a mobile backend.

**Traffic volume.** Average 30,000 requests/sec, peak-to-average ratio of 6x during a launch:

```
Average QPS = 30,000
Peak QPS    = 30,000 × 6 = 180,000
```

Every request needs a check, so the limiter subsystem must sustain 180,000 checks/sec at peak — round up to a 300,000/sec planning target for headroom.

**Worked example: memory footprint.** Per active identity-rule pair, keep a compact record: count (4 bytes), window start (8 bytes), key string (~40 bytes) — call it 96 bytes once Redis's own per-key overhead (hash entry, TTL metadata) is included.

```
Active counters ≈ 80,000 API keys × 2 rules each = 160,000 counters
Memory ≈ 160,000 × 96 bytes ≈ 15.4 MB
```

Trivially small — the whole working set fits in memory on one Redis node with room to spare. Rate-limiter *state* is almost never the bottleneck; the bottleneck is the *rate of small operations* against that state.

**Worked example: operation rate.** A single well-tuned Redis node handles roughly 100,000-200,000 simple ops/sec. At our peak of 180,000 checks/sec, a single node is already at its comfortable ceiling — this tells you the design needs sharding across multiple nodes by client key, or a local-cache layer absorbing most reads before they ever reach Redis.

**Bandwidth.** Each check plus response is small — say 100 bytes request, 50 bytes response:

```
Bandwidth ≈ 180,000 × 150 bytes ≈ 27 MB/sec ≈ 216 Mbps
```

Comfortably inside a single 1 Gbps NIC — confirming the system is op-rate bound, not bandwidth bound.

## High-Level Architecture

The limiter sits between the edge and application services, consults shared state to decide, and annotates or rejects the request. A config layer feeds it rules; it emits metrics for the humans watching it.

```mermaid
flowchart LR
    C["Client"] --> G["API gateway"]
    G --> RL["Rate limiter service"]
    RL --> S["Shared counter store (Redis cluster)"]
    RL --> CFG["Rule config store"]
    G -->|"allowed"| A["Application services"]
    RL -->|"429 rejected"| C
    RL --> M["Metrics / logging pipeline"]
    CFG --> ADM["Admin / config API"]
```

A request arrives at the gateway, which is the natural enforcement point since every request already passes through it. The gateway calls the limiter (often an embedded library or sidecar, for latency reasons) with the caller's identity and endpoint. The limiter resolves applicable rules — cached locally, refreshed on a short interval or pub/sub push — then performs an atomic check-and-increment against the shared store, typically Redis for its speed and native scripting support. If it passes, the request proceeds and response headers get stamped with remaining quota and reset time. If it fails, the gateway short-circuits with a 429 before backend capacity is spent. Every decision is sampled into metrics so operators can tune rules without guessing.

## Deep Dives

### Where to enforce the limit

You have four real choices, not mutually exclusive.

**Client-side.** An SDK can self-throttle — track its own call rate and delay before requests leave the process. Good citizenship, but not enforcement: nothing stops a client from ignoring the SDK and hitting raw HTTP. Treat it as a courtesy layer, never the source of truth.

**Edge/CDN.** For coarse, IP-based limits (blunt abuse mitigation, "no more than N/sec from one source"), an edge network can drop traffic before it reaches your infrastructure at all — cheap and enormous scale, but too coarse for per-user or per-plan quotas since the edge usually lacks your application identity model.

**Gateway/middleware.** The default answer for a general-purpose limiter, matching the architecture above. It sees authenticated identity, sits in front of every service for centralized enforcement, and is the natural place to attach the 429 contract. The cost: every request now depends on the limiter's availability and latency.

**Application/service layer.** Useful for resource-specific protection orthogonal to the gateway's quota — e.g., a search service guarding an expensive index independent of the caller's overall API budget. Pushing *all* limiting down here duplicates logic across services and scatters the "what's my quota" answer.

Most real systems converge on: coarse abuse protection at the edge, identity-aware quota enforcement at the gateway, occasional resource-specific limits at the service layer. Don't make one layer do everything.

### The algorithm zoo: five ways to count

**Token bucket.** A bucket holds up to `capacity` tokens, refilling at a fixed `rate`/sec. Each request consumes one token; empty bucket rejects. Unused capacity permits a controlled burst.

**Worked example:** capacity = 50, refill rate = 10/sec. A client idle for 10+ seconds has a full bucket and can fire 50 requests instantly — the burst allowance — then must wait, since refill is only 10/sec afterward: request 51 waits roughly 100 ms for the next token.

```mermaid
flowchart TD
    T["Timer refills bucket at fixed rate"] --> B["Token bucket (current, capacity)"]
    R["Request arrives"] --> Ck{"Token available?"}
    B --> Ck
    Ck -->|"yes: consume one token"| Allow["Allow request"]
    Ck -->|"no"| Deny["Reject (429)"]
```

Token bucket is the most commonly deployed algorithm because it matches real client behavior — bursty, not smooth — while still enforcing a long-run average.

**Leaky bucket.** Requests enter a fixed-size queue and are processed ("leaked") at a constant rate regardless of arrival pattern; a full queue drops new requests. Output is perfectly smoothed, useful for protecting a downstream resource that can't tolerate rate variance, but it adds queuing latency and blocks legitimate bursts entirely.

**Fixed window counter.** Divide time into fixed windows (e.g., per wall-clock minute), one counter per window, reset at the boundary. Cheap, but has a boundary problem.

**Worked example:** limit = 100/minute. A client sends 100 requests in the last second of window N (allowed) and another 100 in the first second of window N+1 (also allowed, fresh counter) — 200 requests in a 2-second span, double the intended rate, entirely legal under a naive fixed window.

**Sliding window log.** Keep a timestamped log of accepted requests per identity (e.g., a Redis sorted set). To check, drop entries older than `now - window`, count what's left. Exact, no boundary problem, but memory scales with request *volume*, not identity count — a client sending 1,000/minute needs up to 1,000 log entries.

**Sliding window counter.** A compromise: keep current and previous fixed-window counts, weight the previous by remaining overlap.

**Worked example:** limit = 100/minute, 15 seconds into the new window (25% elapsed). Previous window had 80, current has 20 so far:

```
Estimated count = current + previous × (1 − elapsed_fraction)
                = 20 + 80 × 0.75
                = 20 + 60 = 80
```

Under the limit of 100, so allowed — correctly discounting the older window as time moves forward. It's an approximation with bounded error, but it's what most production limiters actually run: 90% of the log's correctness for a fraction of its memory.

### Distributed state: config management and shared counters

**Config management.** Limits change without a deploy: a customer negotiates a higher tier, an abusive key needs an emergency throttle. Treat rules as data — a small versioned config service or replicated table, with each enforcement node holding a short-TTL local cache so config reads don't sit on every request's critical path. Pushing updates via pub/sub invalidation (not only TTL expiry) gets propagation to sub-second.

**The core distributed problem.** With more than one gateway instance, "the counter" can't live in any one instance's memory — two instances would each think a client has its full quota, doubling the effective limit. The fix is a shared, fast store — Redis, for speed and atomic scripting — but sharing state reintroduces the classic race: two concurrent requests both read count=99 (limit 100), both decide "allowed," both write 100 — one extra request slips through per race. At low concurrency it's a rounding error; against a popular key at high concurrency it can meaningfully erode the limit.

The fix is making check-and-increment one atomic operation instead of a separate read then write. Redis's `INCR` is already atomic for a bare counter; pairing it with `EXPIRE` covers a basic fixed window. Anything with conditional logic — token-bucket refill math, sliding-window weighting — needs a Lua script via `EVAL`, since Redis runs a script to completion without interleaving other clients.

```lua
-- simplified token-bucket check, executed atomically via EVAL
local key, capacity, refill_rate, now =
  KEYS[1], tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local bucket = redis.call("HMGET", key, "tokens", "last_refill")
local tokens = tonumber(bucket[1]) or capacity
local last_refill = tonumber(bucket[2]) or now
tokens = math.min(capacity, tokens + math.max(0, now - last_refill) * refill_rate)
if tokens < 1 then
  redis.call("HMSET", key, "tokens", tokens, "last_refill", now)
  return 0
end
redis.call("HMSET", key, "tokens", tokens - 1, "last_refill", now)
redis.call("EXPIRE", key, 3600)
return 1
```

This closes the race because Redis executes the whole script as one indivisible step.

**Synchronization across regions.** Within a region, one Redis cluster gives consistent enforcement essentially for free. Across regions it's harder: a global Redis instance adds cross-region latency to every check, usually blowing the latency budget; independent per-region counters let a client through up to `limit × region_count` if it hits multiple regions at once. Most systems divide the global limit by region count and enforce locally (simple, some slack, no cross-region calls), or run async reconciliation that tightens enforcement only when aggregate usage trends over budget. Exact global synchronous enforcement is rarely worth the latency cost.

```mermaid
sequenceDiagram
    participant A as Instance A
    participant B as Instance B
    participant R as Redis Lua script
    A->>R: EVAL check_and_incr(key, limit)
    B->>R: EVAL check_and_incr(key, limit)
    R-->>A: allow, count now 100
    R-->>B: reject, limit already reached
    Note over R: Script execution is serialized,<br/>no double-increment race
```

### Talking to the client: response semantics and failure posture

**Response semantics.** A rejection should return HTTP 429, not a generic 403 or 503, so clients and monitoring can distinguish "over budget" from "unauthorized" or "we're broken." Include a limit header (the ceiling), a remaining header (quota left this window), a reset header (when the window rolls over), and `Retry-After` (how long to wait). Populate these on successful requests too, not just rejections, so clients can throttle proactively instead of discovering the limit by hitting it.

**Fail-open vs. fail-closed.** When the shared store is unreachable — cluster down, network partition — "the limiter breaks" cannot mean "the whole API breaks." Fail-open lets requests through, protecting availability at the cost of temporarily losing protection; fail-closed rejects everything, protecting the backend at the cost of an outage for legitimate traffic during a blip. Most systems fail open for general traffic (an unprotected minute usually beats an outage) but fail closed for sensitive endpoints — login attempts, password resets, checkout submission — where an unchecked burst is the worse outcome. Make this a per-rule setting, not one global switch.

### Monitoring and tuning

A limiter you can't observe is one you'll eventually tune wrong. Track: 429 rate per rule and per client (a spike means either a client retry-loop bug or a limit that's too tight); p50/p99 latency of the check itself (a small per-call tax that compounds across your whole traffic volume); and the shared store's saturation (connection pool exhaustion, command latency, memory pressure) since that's your real dependency risk. Alert on sustained high rejection for a *specific* client, not just aggregate volume — aggregates hide one abusive key inside otherwise-healthy traffic. Feed real usage percentiles back into rule-setting: a limit picked from a spreadsheet should be revisited against actual p95/p99 usage within the first weeks, since guessed limits are wrong more often than right.

## Trade-offs

| Algorithm | Burst handling | Memory per identity | Precision | Implementation complexity |
|---|---|---|---|---|
| Token bucket | Controlled burst up to capacity, then smooths to refill rate | Small, fixed record | Exact | Low-medium (refill math) |
| Leaky bucket | None — output strictly smoothed | Small-medium (queue state) | Exact for output rate | Medium (queue management) |
| Fixed window counter | Can double at window boundary | Smallest (one counter + TTL) | Approximate (boundary flaw) | Lowest |
| Sliding window log | No boundary flaw, exact | Large — scales with request volume | Exact | Medium-high |
| Sliding window counter | No boundary flaw, small approximation error | Small (two counters) | Approximate, bounded error | Medium |

| Coordination strategy | Latency added | Consistency | Ops burden | Best fit |
|---|---|---|---|---|
| Local in-memory per instance | ~0 ms | None across instances | Lowest | Advisory limits only |
| Shared Redis + atomic Lua | ~0.5-2 ms | Strong within a region | Medium (Redis HA) | Default for gateway-level limiting |
| Shared Redis, plain INCR+EXPIRE | ~0.5-2 ms | Strong for simple counters, weak for conditional logic | Medium | Simple fixed-window limits only |
| Per-region counters, no sync | ~0 ms extra | Weak globally (up to N× over-limit) | Low | Global APIs with acceptable slack |
| Global synchronous store | 50-150+ ms cross-region | Strong globally | High | Rare — only when over-limit is unacceptable |

## Failure Modes and Pitfalls

**Clock skew breaking window boundaries.** Fixed and sliding window schemes depend on synchronized clocks. A drifting instance can compute a different window boundary than its peers, effectively giving one client two overlapping "fresh" windows. Use NTP-synced hosts and let the shared store, not local clocks, be the source of truth for "now."

**Hot key contention.** A single very popular API key, or a shared IP behind a corporate NAT, can turn one counter into a hotspot a single shard can't serve fast enough — inflating latency for that client even though the cluster overall is healthy. Sharding by identity hash helps; a genuinely enormous client may need a dedicated counting path.

**Thundering herd on reset.** If many clients' windows reset at the same wall-clock boundary, you get a synchronized burst right after every reset. Stagger window start times per client (offset by a hash of the identity) to smooth this out.

**Retry storms from bad clients.** A client that retries immediately on 429 without honoring `Retry-After` turns rejection into more load, not less — the response contract matters as much as the algorithm.

**Treating the limiter as free.** A "quick Redis check" is itself a service with its own capacity planning and on-call burden at real traffic volumes. Size and monitor it like any other critical-path dependency.

**Conflating abuse detection with rate limiting.** A limiter enforces an agreed quota; it doesn't detect credential stuffing or coordinated bot traffic on its own. Sustained abuse below the limit needs a separate detection layer, not a tighter counter.

## Real-World Systems

Stripe's public API documentation describes a token-bucket-style limiter with per-endpoint burst allowances, smoothing bursty client traffic rather than enforcing a rigid per-second cap — real client libraries batch and retry in ways a naive fixed window punishes unfairly.

Cloudflare operates rate limiting across a globally distributed edge network, where the challenge is approximating a count across thousands of nodes without a synchronous round trip per request; they've publicly described counting approaches that trade some precision for local, low-latency enforcement.

Amazon API Gateway exposes both account-level and per-API-key throttling backed by a token-bucket model, with separate steady-state rate and burst-capacity settings — a direct reflection of the token bucket's two knobs being the right level of control for end users.

Nginx's `limit_req` module, widely used in front of many services, implements leaky bucket at the web-server layer — illustrating leaky bucket's real niche: smoothing delivery to a fixed-capacity backend rather than granting bursts.

Redis itself, beyond being the common storage layer for other systems, ships documentation for implementing rate limiting directly with `INCR`/`EXPIRE` and Lua scripting, which is why it's the default building block in nearly every public write-up of this problem.

## Interview Q&A

**How would you rate-limit an unauthenticated endpoint where you only have an IP address?**
Fall back to IP-based buckets, kept deliberately generous since NATed networks put many real users behind one IP. Combine with a secondary, tighter limit on more specific signals (device fingerprint, session cookie) where available.

**What happens if two data centers each enforce the limit independently and a client hits both?**
The client can get up to `limit × region_count` through in the worst case. Either divide the configured limit by region count for local enforcement, or invest in async reconciliation that tightens enforcement once aggregate usage crosses a threshold.

**Why not just use the database you already have instead of adding Redis?**
A general-purpose relational database isn't tuned for millions of tiny atomic increments per second at sub-millisecond latency alongside your normal transactional load. Redis is purpose-built for this access pattern, and isolating it keeps a rate-limiter incident from taking down your primary store.

**How do you avoid the rate limiter itself becoming the bottleneck at very high QPS?**
Push reads toward a local cache with a short TTL so most checks skip the network round trip; shard the shared store by identity so no single node absorbs all traffic; keep the atomic operation as small as possible — one Lua script call, not several round trips.

**A client insists they're under their documented limit but keeps getting throttled — how do you debug it?**
Check for clock skew or window misalignment causing a boundary artifact, check whether the identity (IP, API key) is shared with other traffic, and inspect the actual counter state in the store rather than trusting the client's own request log.

**When would you deliberately choose a less precise algorithm over an exact one?**
When the identity's request volume is high enough that an exact method's memory cost (a full timestamp log) becomes expensive at scale, and a small, bounded overcount is an acceptable trade for a fixed, small memory footprint — exactly the case sliding window counter targets.

**How would you let a customer check their current rate-limit status without consuming quota?**
Expose the same headers (limit, remaining, reset) through a lightweight read-only status endpoint that queries the shared store without incrementing it.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Token bucket | "Same as leaky bucket" | Tokens accumulate at a fixed rate up to a capacity; each request consumes one. Unused capacity permits controlled bursts, unlike leaky bucket's smoothed output. |
| Leaky bucket | "Allows bursts like token bucket" | Requests queue and are released at a constant rate; smooths output regardless of input burstiness and drops requests once the queue is full. |
| Fixed window counter | "Precise enough for any use case" | A counter reset at fixed wall-clock intervals; simple and cheap, but permits up to 2x the limit across a window boundary. |
| Sliding window log | "Same cost as a counter" | Stores a timestamp per accepted request and counts entries in the trailing window; exact, but memory scales with request volume, not identity count. |
| Sliding window counter | "It's exact" | Blends current and previous fixed-window counts, weighted by elapsed time, trading a small bounded error for constant, small memory use. |
| Fail-open | "It means the limiter is broken" | A deliberate policy allowing requests through when the limiter's dependency is unreachable, prioritizing availability over strict enforcement. |
| Fail-closed | "Always the safer choice" | A deliberate policy rejecting requests when the limiter's dependency is unreachable; appropriate for sensitive or expensive endpoints, not a universal default. |
| Retry-After header | "Optional metadata" | An HTTP response header telling a client how long to wait before retrying; honoring it prevents a 429 from becoming a retry storm. |
| Atomic increment | "Any INCR call is automatically race-free across operations" | A single indivisible read-modify-write (e.g., Redis `INCR`, or a Lua script via `EVAL`). Atomicity holds for that one operation; composing several separate atomic calls can still reintroduce a race. |
| Hot key | "Only matters for very large datasets" | A single counting key receiving disproportionate traffic, capable of saturating one shard even when the overall cluster has spare capacity. |

## Further Reading

- [Cloudflare Blog: Counting things — a lot of different things](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/) — a public engineering account of approximate counting at edge scale.
- [Stripe API Documentation: Rate Limits](https://stripe.com/docs/rate-limits) — the officially documented contract for a widely used production API.
- [Amazon API Gateway Developer Guide: Throttle API requests](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html) — official docs of a token-bucket-based throttling model exposed as a product feature.
- [NGINX Blog: Rate Limiting with NGINX](https://www.nginx.com/blog/rate-limiting-nginx/) — a canonical explanation of the leaky-bucket `limit_req` module.
- [Redis Documentation: Rate limiting patterns](https://redis.io/glossary/rate-limiting/) — the standard reference for atomic counters and Lua-scripted limiting.
- [Figma Blog: An alternative approach to rate limiting](https://www.figma.com/blog/an-alternative-approach-to-rate-limiting/) — trade-offs discovered building a limiter for a real, large-scale product.
