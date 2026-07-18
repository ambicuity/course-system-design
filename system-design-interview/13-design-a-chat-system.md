# Design A Chat System

## The Problem

You're asked to design a chat system: something in the spirit of WhatsApp, Slack, or iMessage. On the surface it looks like a CRUD app with extra steps — users send messages, messages get stored, other users read them. The reason this problem shows up constantly in interviews and in real infrastructure teams is that it forces you to reconcile three things that don't naturally cooperate: near-real-time delivery, durable ordered history, and a client population that is mostly offline at any given moment.

A REST API with a database is fine for "store a message." It falls apart the moment you need "tell the other participant within a couple hundred milliseconds that a message arrived," because request/response has no way for the server to push to a client that isn't currently asking. So you need persistent connections, which means tracking *where* every user's connection currently lives across a fleet of servers, which means a discovery layer most CRUD systems never touch. Layer on group chats with thousands of members, multiple devices per user, and users who reappear after days offline, and you get a genuinely hard distributed systems problem behind a deceptively simple product surface.

The sub-problems generalize well beyond chat. Connection management generalizes to any push-based system (live scores, collaborative editing, multiplayer games). Per-conversation ordering generalizes to any log-structured data problem. Fanout-on-write versus fanout-on-read generalizes to feeds, notifications, and pub/sub broadly. Understanding chat well means understanding a meaningful fraction of real-time systems design.

## Requirements and Scope

**Functional requirements** (a general-purpose chat product, not a specific vendor):

- One-to-one messaging with text and small attachments (images, short clips).
- Group conversations, from small friend groups (up to ~250 members) to large broadcast-style channels (tens of thousands of members).
- Near-real-time delivery when the recipient is online; a notification and durable storage when they're not.
- Multi-device support — the same account reads a consistent conversation state from a phone, laptop, and tablet.
- Online/last-active presence for contacts.
- Durable message history, retrievable months back without loss.
- Sent/delivered/read receipts for 1:1 and small groups.

**Nonfunctional requirements**, with concrete numbers used throughout this lesson:

- **Scale**: 150 million daily active users (DAU), averaging 40 messages/day each.
- **Latency**: end-to-end delivery under 250 ms at p50 and under 1 s at p99 when both parties are connected.
- **Availability**: 99.95% for the messaging path; brief reconnects are fine, message loss is not.
- **Durability**: once acknowledged, a message must survive even a data-center failure.
- **Ordering**: strict order within one conversation; no requirement for a global cross-conversation order.
- **Consistency**: eventual consistency is fine for presence and receipts; message content needs no silent drops or duplicates.

**Scoping questions worth asking**, since the right architecture shifts a lot depending on the answers:

- 1:1 only, or groups too — and if groups, what's the realistic max size (50 vs 50,000 changes the fanout strategy entirely)?
- Is end-to-end encryption required, or is TLS plus encryption-at-rest sufficient?
- Mobile-first (push notifications matter a lot) or desktop-first (persistent connections are cheaper to assume)?
- How long must history remain retrievable — 30 days, or forever?
- Is multi-device sync in scope for v1, or is one active session per account acceptable?
- Is media in scope, or just text — media changes storage and CDN requirements substantially?

## Back-of-the-Envelope

**Worked example: message throughput.** 150,000,000 DAU × 40 messages/day = 6,000,000,000 messages/day. Average QPS = 6,000,000,000 / 86,400 ≈ 69,444 messages/second. Assume a 5x peak-to-average ratio (evening and lunch concentration), giving a peak write QPS of roughly 350,000 messages/second. Reads (recipients fetching, plus receipts) run comparable or higher — call it 400,000–500,000 QPS at peak.

**Worked example: storage for message history.** Assume an average serialized message (body + IDs + timestamp + metadata) is ~150 bytes, retained indefinitely. 6,000,000,000 × 150 bytes ≈ 900 GB/day. Over a year: 900 GB × 365 ≈ 328 TB/year raw. With 3x replication for durability, that's roughly 1 PB/year just for message rows — the reason chat systems lean on storage engines built for high write throughput and cheap horizontal scaling rather than a single relational primary.

**Worked example: connection server capacity.** Assume 40% of DAU are concurrently connected at peak: 60,000,000 concurrent WebSocket connections. If one connection server comfortably holds 50,000 persistent connections with headroom for heartbeat and framing CPU, you need 60,000,000 / 50,000 = 1,200 connection servers at peak — which is why service discovery for "which of 1,200+ machines holds this user's socket" is a first-class problem, not an afterthought.

**Worked example: bandwidth and heartbeat load.** At 350,000 messages/second with an average ~400-byte delivered envelope, delivery bandwidth is 350,000 × 400 ≈ 140 MB/s ≈ 1.12 Gbps, before heartbeats. If each of the 60,000,000 connections pings every 30 seconds, that's 60,000,000 / 30 = 2,000,000 heartbeats/second — larger than message-send QPS itself, which is why presence needs its own lightweight path rather than sharing the message pipeline.

## High-Level Architecture

A chat system splits into a **connection layer** (stateful, holds live sockets), a **stateless service layer** (auth, validation, fanout decisions), and **storage/messaging backbones** (durable message store, sync cursors, presence, and a queue decoupling send from fanout).

```mermaid
flowchart LR
  Client["Mobile / web client"] -->|"WebSocket"| GW["Connection gateway"]
  GW --> CS1["Connection server A"]
  GW --> CS2["Connection server B"]
  CS1 --> API["Chat service (stateless)"]
  CS2 --> API
  API --> Q["Message queue"]
  Q --> Fanout["Fanout worker"]
  Fanout --> CS1
  Fanout --> CS2
  API --> MsgDB["Message store (LSM-based)"]
  API --> Presence["Presence store (in-memory)"]
  Fanout --> Push["Push gateway"]
  Push --> APNsFCM["APNs / FCM"]
```

A client opens a persistent WebSocket through the **connection gateway**, which load-balances and records — in a shared registry — which connection server holds that user's socket. When a client sends a message, it reaches whichever connection server holds its socket, gets forwarded to the stateless **chat service** for validation, and is durably written to the **message store** before the sender gets an ack. The write is also published to a **message queue**, decoupling "safely stored" from "delivered to every recipient." A **fanout worker** consumes that queue, looks up live sockets via the same registry, and pushes down them; if a recipient has no live connection, it hands off to the **push gateway**, which talks to APNs/FCM instead. The **presence store** is deliberately separate and in-memory — high-volume, low-value-per-write, cheap to lose and recompute from fresh heartbeats, unlike message content.

## Deep Dives

### Scoping the Conversation Model: 1:1, Small Groups, and Large Channels

Not all "conversations" are the same workload, and treating them identically is the most common design mistake in this exercise.

A **1:1 conversation** has two participants — fanout is trivial, at most a couple of live sockets to push to, cheap enough to do synchronously in the request path. A **small group** (up to ~250 members) still fits **fanout-on-write**: the fanout worker looks up every member's connection(s) and pushes to each, at most a few hundred socket writes per message. A **large channel** (tens of thousands to millions of mostly-reading members) breaks that assumption — pushing synchronously to 500,000 live sockets creates a write burst that can knock over the connection layer. These switch to **fanout-on-read**: store the message once, keep a lightweight per-user cursor of "last read position," and let clients pull on activity, or push only in small rate-limited batches.

```mermaid
flowchart TD
  Msg["New message arrives"] --> Size{"Conversation size"}
  Size -->|"1:1 or small group"| Push["Fanout-on-write: push to live sockets"]
  Size -->|"Large channel"| Store["Store once, advance cursor"]
  Store --> Pull["Clients pull on activity"]
  Store --> Batch["Batched, rate-limited push"]
```

The scoping question "what's the max group size?" from earlier determines which strategy is safe as a default; real systems implement both and pick per-conversation based on member count.

### The Connection Layer: WebSockets and Service Discovery

Chat needs the server to push to a client without being asked first. Plain HTTP can't do that; you need long-polling, SSE, or a full-duplex socket. **WebSocket** is standard for chat because it's bidirectional over one long-lived TCP connection — client and server both send on the same channel without repeated handshake overhead. Long-polling works as a network-restrictive fallback but wastes a request cycle per idle interval; SSE is push-only and needs a second channel for client-to-server sends.

The consequence is that **connection servers become stateful** — a given user's live socket exists on exactly one instance at a time. This is why the connection layer needs a **connection registry**: a fast key-value store mapping `user_id → (connection_server_id, socket_handle)`, updated on connect/disconnect, extended to a set of `(device_id, server_id)` pairs for multi-device. The fanout worker consults it before every delivery; if the user isn't present, it falls through to push notifications.

Connection server failure needs explicit handling: every socket on a crashed instance is gone, and registry entries pointing to it are stale until clients detect the drop and reconnect elsewhere. Because reconnect storms after an outage can overwhelm the gateway, production systems add jittered backoff so reconnects don't all land in the same second.

### The Message Send Path: IDs, Ordering, and Delivery

Two problems sit at the center of the send path: how clients agree on order within a conversation, and what actually happens end-to-end.

A single auto-increment key doesn't scale horizontally, and wall-clock timestamps alone are unreliable — clocks drift, and near-simultaneous sends need a stable tiebreak. The practical answer is a **conversation-scoped monotonic sequence number**, paired with a globally unique message ID (Snowflake-style: timestamp bits + shard bits + per-millisecond counter) for storage and deduplication. Clients sort by sequence number for stable order and detect gaps to know when to re-fetch.

**Worked example: message ID composition.** A 64-bit ID split as 41 bits of millisecond timestamp, 10 bits of shard/worker ID (1,024 generators), and 12 bits of per-millisecond sequence (4,096 per generator) supports 1,024 × 4,096 ≈ 4.19 million unique IDs per millisecond cluster-wide — far above our peak of 350,000 messages/second (350 per millisecond).

```mermaid
sequenceDiagram
  participant A as Sender client
  participant CS as Connection server
  participant Chat as Chat service
  participant DB as Message store
  participant Q as Queue
  participant Fan as Fanout worker
  participant B as Recipient client

  A->>CS: Send message (conversation_id, body, client_msg_id)
  CS->>Chat: Forward with auth context
  Chat->>DB: Write message, assign seq_no
  DB-->>Chat: Write acknowledged
  Chat-->>A: Sent tick
  Chat->>Q: Publish fanout event
  Q->>Fan: Consume event
  Fan->>B: Push over live socket
  B-->>Fan: Delivery ack
```

Two details matter. First, the client sends a `client_msg_id` (a UUID) so retries are idempotent — a resend after a missed ack doesn't create a duplicate message. Second, the "sent" tick fires once the store durably has the write, not after fanout completes, since fanout latency shouldn't block the sender's UI.

### Storage for Message History and Multi-Device Sync

Message history is write-heavy, append-mostly, and queried by range scan within a conversation — you rarely join across conversations. That matches a **wide-column store built on an LSM-tree** (the Cassandra/HBase/Bigtable family) better than a single relational database: LSM engines turn writes into cheap sequential appends, the data partitions naturally by conversation ID for shard-free horizontal scaling, and range scans within a partition are the storage engine's best case.

```sql
-- Partition key: conversation_id. Clustering key: seq_no (descending).
CREATE TABLE messages_by_conversation (
  conversation_id  BIGINT,
  seq_no           BIGINT,
  message_id       BIGINT,
  sender_id        BIGINT,
  body             TEXT,
  sent_at          TIMESTAMP,
  PRIMARY KEY (conversation_id, seq_no)
) WITH CLUSTERING ORDER BY (seq_no DESC);
```

This makes "latest 50 messages" a single partition read and "everything after seq_no S" a bounded range scan, with no secondary index needed.

Multi-device sync builds on the same sequence number: each device keeps a **per-device cursor** — the highest sequence number it has synced, per conversation — instead of tracking read-state per message per device. On reconnect, a device asks for everything after its cursor, and the server answers with the range scan above. A brand-new device simply starts its cursor at zero (or a bounded window) and backfills forward.

**Worked example: cursor-based catch-up.** A user offline for 6 hours in an active group chat (400 messages sent in that window) reconnects and sends one request with its last `seq_no`. The server returns one bounded scan of up to 400 rows — cost proportional to missed messages, not to missed messages times devices times per-message read-state rows.

### Presence, Group Fanout Limits, and Offline Delivery

**Presence** runs on lightweight heartbeats: each client pings its connection server on an interval (30 seconds, from the estimate above), refreshing a TTL-based key (`user_id → last_seen_at`) that expires if not renewed. Presence changes are worth telling *someone*, not everyone — broadcasting every flip to a user's whole contact list doesn't scale, so fanout is scoped to users actively viewing that contact's profile or conversation, using the connection registry to find them.

```mermaid
flowchart LR
  HB["Client heartbeat"] --> Store["Presence store (TTL key)"]
  Store --> Change{"Status changed?"}
  Change -->|"yes"| Scoped["Fanout to active viewers only"]
  Change -->|"no"| Noop["No fanout"]
```

**Group fanout limits** follow directly from the earlier scoping discussion: fanout-on-write stays cheap up to a few hundred members, since a few hundred registry lookups and socket pushes per message is bounded and fast. Past that, the same worker doing tens of thousands of lookups per message becomes a hot spot, so production systems cap eager push at a configured member-count threshold and fall back to pull plus batched, rate-limited notifications beyond it.

**Push notifications for offline users** are the fallback whenever the registry shows no live socket (including backgrounded mobile apps). The fanout worker hands off to a push gateway talking to Apple's APNs and Google's FCM, which queue and retry delivery independently of your own connection servers — a deliberately separate path, since push token formats, payload limits, and retry semantics differ entirely from a live socket write.

A brief note on **end-to-end encryption**: if required, the server can no longer read message bodies, which rules out server-side full-text search, content moderation, and rich link previews unless those move to the client or are dropped entirely. Adding a device also requires a key-distribution scheme (per-device keys, re-wrapping message keys for a newly trusted device) that meaningfully complicates the multi-device sync design above. E2EE is a legitimate requirement, but not a free add-on — it changes what the server is allowed to know.

## Trade-offs

| Dimension | Fanout-on-write (push) | Fanout-on-read (pull) |
|---|---|---|
| Best fit | 1:1 and small/medium groups | Large broadcast channels |
| Delivery latency | Low — pushed immediately | Higher — depends on poll/pull timing |
| Write-time cost | O(members) per message | O(1) per message |
| Read-time cost | ~O(1), already pushed | O(missed messages) per catch-up |
| Failure mode at load | Thundering herd on huge groups | Stale reads if pull interval too long |

| Connection transport | Latency | Complexity | Notes |
|---|---|---|---|
| WebSocket | Lowest, full duplex | Moderate — needs sticky registry | Standard choice for chat |
| Long polling | Moderate, extra round trips | Low, plain HTTP | Fallback for restrictive networks |
| Server-Sent Events | Low, push-only | Low | No native client-to-server channel |

| Storage engine | Write throughput | Query flexibility | Ops burden |
|---|---|---|---|
| Wide-column / LSM | Very high, sequential appends | Narrow — partition + range scan | Moderate — compaction, repair |
| Relational, single primary | Limited by one writer | Rich — joins, ad hoc queries | Low at small scale, hard to shard later |
| Document store | High | Flexible schema, moderate power | Moderate |

The theme across all three: chat trades query flexibility and simplicity for write throughput and horizontal scale, because the workload is overwhelmingly write-heavy and partitions naturally by conversation.

## Failure Modes and Pitfalls

**Treating the connection layer as stateless.** Drawing connection servers behind a plain round-robin balancer with no registry leaves you unable to explain how a message finds a specific socket. Connection servers are stateful; the registry is not optional.

**Reconnect storms.** When a connection server or zone goes down, every client it held reconnects near-simultaneously. Without jittered backoff, the newly-targeted servers get hit with a self-inflicted spike that can cascade.

**Fanout-on-write assumed to scale everywhere.** Teams ship 1:1 chat, then bolt groups onto the same eager-push path, and discover in production that one message to a 100,000-member channel knocks over the fanout tier.

**Double delivery from naive retries.** Without a stable `client_msg_id` (or idempotent fanout pushes), users see duplicate messages on retry.

**Clock-based ordering.** Server timestamps alone break under clock skew and near-simultaneous sends. Order by conversation-scoped sequence number; keep timestamps as metadata only.

**Presence treated as a delivery guarantee.** Presence is stale by up to a heartbeat interval. Skipping the push-notification fallback because "presence says online" silently drops messages when a socket died just after the last heartbeat.

**Unbounded history queries.** "Load all messages" without pagination by sequence number works in a 50-message demo and falls over on a 200,000-message conversation.

**No backpressure on the fanout queue.** Without backpressure or dead-lettering, a slow patch of consumers (a push-provider outage, say) causes unbounded queue growth instead of graceful degradation.

## Real-World Systems

WhatsApp is a widely cited example of using Erlang/OTP for its connection tier, since the BEAM VM's lightweight process model made holding millions of concurrent connections per machine practical without one OS thread per connection.

Discord has published on its message-storage evolution — from MongoDB to Cassandra and later a customized approach — as volume grew into the hundreds of billions of messages, citing the mismatch between document/relational query patterns and the append-heavy, partition-by-channel access pattern chat naturally has.

Slack has written about a WebSocket-based Gateway tier in front of a channel-server abstraction, plus the operational challenge of running presence and typing indicators at organization scale without that "soft" traffic crowding out actual message delivery capacity.

Signal's publicly documented protocol is the canonical reference for E2EE messaging — its double-ratchet key management is the standard answer to rotating encryption keys per message while tolerating out-of-order delivery, directly relevant to the E2EE trade-offs above.

Meta has published on presence infrastructure at social-graph scale, explaining why naively notifying a user's entire friend list on every status change doesn't work, and why scoping updates to actively-viewing clients is necessary instead.

## Interview Q&A

**Q: How would the design change for a 100,000-member group versus a 20-member group?**
For 20, plain fanout-on-write is fine — a handful of registry lookups and pushes per message. For 100,000, switch to fanout-on-read: store once, let members pull via their cursor, and use batched rate-limited push instead of synchronous fanout to every socket.

**Q: How do you guarantee a message isn't lost if the connection server crashes right after receiving it?**
Only ack "sent" once the message store durably has the write, not when the connection server merely received the bytes. If it crashes first, the client's retry (with its `client_msg_id`) safely resends without duplicating.

**Q: Why not a relational database with a single writer for message history?**
A single writer caps throughput at what one machine can sustain and forces painful manual sharding later. A wide-column store partitioned by conversation ID scales writes linearly with node count from day one.

**Q: How does multi-device sync avoid re-sending every message to every device on reconnect?**
Each device tracks its own last-synced sequence number per conversation and asks only for messages after that cursor — a bounded range scan, not a full history replay.

**Q: What's the difference between "delivered" and "read" receipts?**
"Delivered" is a transport-layer fact — the message reached a live socket or push landed. "Read" is a client-reported event, batched and written back explicitly, and inherently less reliable since it depends on client behavior and privacy settings.

**Q: How do you add typing indicators without hurting message delivery latency?**
Route them through the same connection layer but as fire-and-forget, non-durable events, never through the guaranteed-delivery queue — losing a typing indicator costs nothing, but delaying a real message for one is unacceptable.

**Q: Why a queue between "message stored" and "fanout," instead of fanning out synchronously?**
Synchronous fanout ties the sender's ack latency to however long delivery to every recipient takes, which is highly variable for groups. A queue lets you ack immediately on storage success and lets fanout retry and backpressure independently.

**Q: How would you support search over message history if the system is end-to-end encrypted?**
Mostly you can't, server-side, since the server never sees plaintext. Realistic options are client-side, on-device indexing or encrypted search schemes with meaningfully weaker guarantees — a genuine open trade-off, not a solved problem.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Fanout | Means broadcasting to everyone in the system | Delivering one produced message to the specific set of recipients subscribed to that conversation or channel |
| WebSocket | A special kind of HTTP request | A persistent, full-duplex protocol starting with an HTTP upgrade handshake, then carrying independent bidirectional frames |
| Presence | Always accurate in real time | A best-effort, heartbeat-derived, TTL-based approximation, stale by up to one heartbeat interval |
| LSM-tree | Just another name for a B-tree index | A storage engine that buffers writes in memory and flushes sorted immutable files, trading read amplification for high sequential write throughput |
| Sequence number | Same thing as a timestamp | A monotonically increasing integer scoped to one conversation, giving stable order independent of clock skew |
| Idempotency key | Only needed for payment APIs | A client-supplied unique ID letting the server recognize and ignore a duplicate retry of the same operation |
| Connection registry | The same thing as a load balancer | A lookup mapping a user/device to the specific stateful server currently holding their live connection |
| Backpressure | Just means the queue is full | A control mechanism where a slower consumer signals an upstream producer to slow down, preventing unbounded growth |
| Sync cursor | A UI scrollbar position | A per-device pointer to the last successfully synced sequence number in a conversation, used to resume after disconnect |
| Push notification | The same channel as in-app delivery | An OS-level, third-party-mediated (APNs/FCM) mechanism used specifically when no live app connection exists |

## Further Reading

- [Discord Engineering: How Discord Stores Trillions of Messages](https://discord.com/blog/how-discord-stores-trillions-of-messages) — a real account of message storage evolution as write volume grew, directly relevant to the storage deep dive.
- [Discord Engineering: How Discord Stores Billions of Messages](https://discord.com/blog/how-discord-stores-billions-of-messages) — the earlier post in the series, useful for the initial relational-to-wide-column rationale.
- [Signal Protocol Documentation](https://signal.org/docs/) — the canonical public spec for the Double Ratchet algorithm underlying modern E2EE messaging.
- [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455) — the protocol spec itself, useful for understanding the handshake and framing underneath the abstraction.
- [Apache Cassandra Documentation: Data Modeling](https://cassandra.apache.org/doc/latest/cassandra/data_modeling/index.html) — official guidance on partition-key and clustering-key design, the basis for the schema used here.
- [Meta Engineering: Building Facebook Messenger](https://engineering.fb.com/2011/04/26/mobile/building-facebook-messenger/) — an early, widely cited public account of a large-scale chat system's design evolution.
- [Firebase Cloud Messaging: Architecture Overview](https://firebase.google.com/docs/cloud-messaging/fcm-architecture) — official docs on push delivery to offline devices, relevant to the offline-delivery deep dive.
