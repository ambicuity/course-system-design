# Distributed Email Service

## The Problem

You're asked to design something like Outlook.com or ProtonMail: a webmail service letting tens of millions of people send, receive, search, and organize email from a browser or native client. On its face this looks like a CRUD app with a fancy UI — messages are just documents with a sender, recipients, a subject, a body, and maybe attachments. The reality is that email is one of the few systems in a modern stack that still has to speak a 1980s wire protocol to strangers on the open internet, survive being targeted by every spam and phishing operation on the planet, and guarantee that a bank statement your user expects actually shows up in their inbox rather than silently vanishing into a spam folder.

The genuinely hard part isn't storing messages — it's everything around the edges. Outbound, you have to convince Gmail, Yahoo, and every corporate gateway that your traffic is legitimate, or password resets get shadow-dropped with no error anywhere. Inbound, you accept mail from anyone, at any volume, including attackers smuggling malware or phishing links past your filters, while still delivering legitimate mail with sub-minute latency. Once a message lands, you need instant full-text search across mailboxes holding hundreds of thousands of messages, threaded conversation views, real-time push to multiple devices, and multi-year retention — all while keeping storage costs sane, since bodies and attachments grow monotonically and are almost never deleted.

The interview version of this problem is: design a system that behaves correctly under adversarial conditions on both sides of the pipe, at a scale where naive per-message database writes collapse. That combination — protocol legacy, trust systems you don't control, and enormous long-tail storage — is what makes this genuinely different from a typical social app.

## Requirements and Scope

**Functional requirements**

- Compose and send email to internal (same-provider) and external (any SMTP-speaking) recipients, with attachments up to a configurable size.
- Receive email addressed to the mailbox from any sender on the internet.
- View a threaded/conversation view, and search the entire mailbox by sender, subject, body text, and attachment filename.
- Organize mail into folders/labels, mark read/unread, flag, and delete (soft-delete with a recovery window).
- Near-real-time notification of new mail to connected clients (web push, mobile push, IMAP IDLE).
- Support standard client protocols (IMAP, a vendor API) alongside the first-party web client.

**Nonfunctional requirements — worked example numbers for this lesson**

- 80 million active mailboxes, averaging 40 messages/day received and 8 messages/day sent per mailbox.
- P99 latency under 5 seconds for internal delivery; under 60 seconds for accept-into-inbox of external mail under normal load.
- Search returns in under 300ms at P95 for a mailbox with up to 500K messages.
- 99.95% availability for send/receive; the read path should degrade gracefully rather than go fully down during partial outages.
- Durability: once acknowledged to the sending MTA, a message must not be lost — a hard requirement, since that acknowledgment is a promise to a third party.
- Average message body 12KB, 0.4 attachments per message at ~900KB average size (most messages have none; a minority of large attachments dominate the average).
- Retention: mail kept indefinitely unless deleted by the user; deleted mail purged after a 30-day trash window.

**Scoping questions worth asking**

- Do we build the receiving MTA and spam filter ourselves, or assume a managed inbound relay?
- Do we need IMAP/POP for third-party clients, or is this API- and webmail-only?
- Is end-to-end encryption in scope, or just transport encryption and encryption at rest?
- Is virus scanning a hard gate before delivery, or an async, non-blocking pass?
- Single-region or multi-region from day one?

## Back-of-the-Envelope

**Worked example: mailbox and message volume**

- 80,000,000 active mailboxes. Inbound: 40 msgs/day × 80M = 3.2 billion inbound messages/day. Outbound: 8 msgs/day × 80M = 640 million sent messages/day, before fan-out.
- Assume average fan-out of 1.5 recipients per send → 640M × 1.5 ≈ 960 million outbound deliveries/day.
- Combined: 3.2B + 0.96B ≈ 4.16 billion message deliveries/day.

**Worked example: average and peak QPS**

- 4.16B / 86,400 seconds ≈ 48,150 messages/sec average. Email traffic is bursty around business hours and skewed toward bulk sends, so a 4x peak-to-average ratio is a reasonable planning assumption.
- Peak throughput ≈ 48,150 × 4 ≈ 192,600 messages/sec system-wide, split roughly ~150K/sec inbound and ~45K/sec outbound at peak.

**Worked example: storage growth per day and per year**

- Treat bodies and attachments separately since attachments dominate and most messages carry none. Bodies: 4.16B × 12KB ≈ 49.9 TB/day. Attachments: 40% of messages carry one, averaging 900KB → 4.16B × 0.4 × 900KB ≈ 1.5 PB/day.
- Total raw ingest: ≈ 1.55 PB/day, or ≈ 566 PB/year before replication or compression.
- With ~1.5x replication/erasure-coding overhead and ~2x compression on text bodies (negligible on already-compressed attachments), realistic effective growth lands around 700-850 PB/year — the reason bodies and attachments belong in object storage with lifecycle tiering, not a relational database.

**Worked example: metadata sizing and push fan-out**

- Each message's metadata row (IDs, sender, subject, flags, timestamp, storage pointer) runs ~500 bytes with indexes: 4.16B/day × 500 bytes ≈ 2.08 TB/day, ≈ 760 TB/year before replication — three orders of magnitude smaller than the blob volume, confirming why metadata and bodies scale on separate systems.
- Assume 25% of mailboxes have an actively connected client at any moment: 20 million concurrent connections, each needing a push within 2 seconds — so the notification fan-out service needs throughput on the same order as inbound QPS (~150K/sec at peak).

These numbers exist to calibrate decisions, not to be memorized: attachments dominate storage, metadata needs sharding by mailbox, and both inbound and notification paths need horizontally scalable queues.

## High-Level Architecture

A minimal version of the diagram before the narrative.

```mermaid
flowchart TD
    Sender["External sender MTA"] --> InboundMX["Inbound MX gateway"]
    InboundMX --> SpamPipe["Spam/virus scan pipeline"]
    SpamPipe --> DeliveryQ["Delivery queue"]
    DeliveryQ --> MailboxSvc["Mailbox service"]
    MailboxSvc --> MetaDB["Metadata DB (sharded)"]
    MailboxSvc --> BlobStore["Object storage (bodies/attachments)"]
    MailboxSvc --> IndexQ["Indexing queue"]
    IndexQ --> SearchIdx["Search index (per-user shards)"]
    MailboxSvc --> NotifySvc["Notification/push service"]
    NotifySvc --> Clients["Web/mobile clients"]
    Clients --> API["Mail API / IMAP gateway"]
    API --> MetaDB
    API --> BlobStore
    API --> SearchIdx
    Client2["Composing user"] --> OutboundAPI["Send API"]
    OutboundAPI --> OutboundQ["Outbound queue"]
    OutboundQ --> OutboundMTA["Outbound MTA pool"]
    OutboundMTA --> Recipient["Recipient's MX"]
```

An external message arrives at the internet-facing inbound MX gateway, passes through a spam/virus scanning pipeline (covered below), then hits a delivery queue that decouples ingestion rate from the mailbox service's write rate — the shock absorber during spam floods or delivery bursts. The mailbox service writes metadata to a sharded database, the body and attachments to object storage, and emits events onto an indexing queue (search) and to the notification service (push).

On the send side, a user composing mail hits a send API, which validates and enqueues the message; a pool of outbound MTA workers handles the SMTP conversation with the recipient's server, including retries and bounce handling. Clients — web, mobile, and third-party IMAP — read through a unified API layer that fans out to the metadata store, object storage, and search index.

Worth calling out: inbound and outbound are architecturally separate pipelines with different failure modes, queues, and often different owning teams. Conflating them into one "mail processing service" makes both harder to scale independently.

## Deep Dives

### Scope: webmail send/receive at large scale

At this scale, three things stop being edge cases and become core design constraints. Spam is not a minority of traffic — unsolicited and malicious mail routinely outnumbers legitimate mail 5:1 or more at the MX edge before any filtering, so the inbound gateway must be provisioned for adversarial volume, not just per-user legitimate traffic. A large share of traffic is transactional bulk mail — receipts, notifications, newsletters — needing different SLAs than "your friend emailed you." And email interoperates with every mail system on earth, so you inherit decades of protocol quirks a same-system chat app never faces. The scope decision affecting everything downstream is whether you run your own inbound MTA fleet and reputation program or sit behind a managed relay — building your own is a multi-quarter investment, not a weekend project.

### Sending path: SMTP handoff, outbound queue, and deliverability

Sending mail well is mostly a reputation and trust problem, not a throughput problem. Here's the flow.

```mermaid
sequenceDiagram
    participant U as User client
    participant A as Send API
    participant Q as Outbound queue
    participant W as Outbound MTA worker
    participant R as Recipient MX
    U->>A: Submit message + recipients
    A->>A: Validate size, rate limit, sign DKIM
    A->>Q: Enqueue per-recipient delivery job
    Q->>W: Dequeue job
    W->>R: SMTP handshake + DATA
    R-->>W: 250 OK or 4xx/5xx
    W->>Q: Ack success or requeue with backoff
```

Once accepted, the send API signs the message with **DKIM** (a cryptographic signature over selected headers and body, verified via a public key in your DNS) so the recipient can confirm origin and integrity. The message splits into one delivery job per recipient domain, batching same-domain recipients into a single SMTP session, and lands on an outbound queue.

Outbound MTA workers speak SMTP directly to the recipient's mail exchanger. A `250 OK` means acceptance for further processing, not final inbox delivery — a distinction that trips up engineers new to this space. A `5xx` is a hard, permanent bounce and shouldn't be retried; a `4xx` is soft/temporary and should retry with exponential backoff over roughly 24-72 hours before bouncing back to the sender.

**SPF** is a DNS TXT record listing IPs authorized to send for your domain, checked against the connecting IP. **DMARC** sits atop SPF and DKIM: a policy record telling receivers what to do on failure (quarantine, reject, none) and where to send aggregate reports. None of the three alone guarantees inbox placement — they're necessary, not sufficient, to avoid the "obviously spoofed" bucket.

What surprises newcomers is **IP warmup**: a fresh sending IP has no history, and providers throttle or junk its mail by default. You ramp volume gradually — a few hundred messages/day, doubling every few days over two to four weeks while watching bounce and complaint rates — before it earns full trust. Skip this and legitimate transactional mail gets silently spam-foldered, one of the most common production incidents here, since the SMTP transaction succeeds and the mail is simply never seen.

### Receiving path: MX ingestion and the spam/virus scanning pipeline

Inbound mail hits your MX servers, which need to be among the most defensively written code in the system, since they accept arbitrary bytes from anonymous, often hostile, senders.

```mermaid
flowchart LR
    Conn["SMTP connection"] --> RepCheck["IP/reputation check"]
    RepCheck --> RateLimit["Per-sender rate limit"]
    RateLimit --> Parse["MIME parse + validate"]
    Parse --> AVScan["Virus/malware scan"]
    AVScan --> SpamScore["Spam scoring model"]
    SpamScore --> Route{"Route decision"}
    Route -->|"clean"| Inbox["Deliver to inbox"]
    Route -->|"suspicious"| Junk["Deliver to spam folder"]
    Route -->|"malicious"| Drop["Reject or quarantine"]
```

Stages run in order of cost, cheapest first, so garbage is rejected before spending CPU on expensive analysis. Connection-level reputation checks (blocklists, reverse DNS sanity) happen before the `DATA` payload is even accepted — far cheaper than accepting and discarding. Per-sender rate limiting stops one compromised account or botnet node from monopolizing capacity. Once accepted, the message is MIME-parsed (tolerating malformed input, since attackers craft malformed MIME to exploit lax parsers), scanned for malware, then scored by a model combining content features, sender reputation, and SPF/DKIM/DMARC results.

Scanning must be **asynchronous relative to SMTP acceptance** wherever possible, since SMTP clients time out and a slow virus scan shouldn't make the sender think delivery failed when it actually succeeded. Most production systems issue `250 OK` once durably queued, then run heavier scans as an async stage before mailbox placement — accepting a brief "pending" window rather than hanging an SMTP client on a slow scanner.

### Storage: metadata, bodies, and mailbox partitioning

A message has two very differently shaped pieces of data, and shoving both into the same store is a common mistake. Metadata — sender, recipients, subject, flags, timestamps, thread ID, a pointer to the body — is small, structured, and queried constantly. Bodies and attachments are large, opaque, and read rarely per byte stored.

The natural split: metadata lives in a horizontally sharded store partitioned by mailbox ID, not message ID — you almost always query "give me this user's mail," so co-locating one user's metadata on one shard avoids fan-out reads. Bodies and attachments live in object storage, addressed by a content hash or generated key, with lifecycle policies moving older attachments to cheaper tiers.

```sql
-- simplified metadata schema, one logical table, sharded by mailbox_id
CREATE TABLE messages (
    mailbox_id     BIGINT NOT NULL,
    message_id     BIGINT NOT NULL,
    thread_id      BIGINT NOT NULL,
    sender         VARCHAR(320) NOT NULL,
    subject        VARCHAR(998),
    flags          SMALLINT NOT NULL DEFAULT 0,
    received_at    TIMESTAMP NOT NULL,
    body_ptr       VARCHAR(256) NOT NULL,  -- object storage key
    size_bytes     INT NOT NULL,
    PRIMARY KEY (mailbox_id, received_at, message_id)
);
```

Folder and thread views are then **denormalized**, not computed live from a join every time: a separate `folder_view` table keyed by `(mailbox_id, folder_id, received_at)` is updated whenever a message is filed, so listing "Inbox, newest first" is a single-shard range scan, not a filter over the whole mailbox. Thread views similarly maintain a `thread_id → [message_id...]` structure updated as messages arrive, instead of recomputing header matching on every read.

**Worked example: partitioning math.** With 80M mailboxes and a target shard size of ~200K mailboxes (to keep per-shard load manageable and rebalancing granular), you need 80,000,000 / 200,000 = 400 shards. With metadata settling around 9.5MB/mailbox/year (760TB/year ÷ 80M mailboxes), each shard holds ~200,000 × 9.5MB ≈ 1.9TB/year — comfortable for a single well-provisioned node group for years before a split is needed, confirming 400 as a reasonable starting count.

Object storage keys should be mailbox-scoped (e.g., `mailbox/{mailbox_id}/{message_id}/body`) so per-user export or deletion is a prefix scan, not a global search. Attachments above a threshold (say 5MB) should be chunked to bound read latency and allow partial reads for previews.

### Search, threading, sync, and reliability across data centers

Full-text search cannot run as a live query against the metadata store — scanning opaque body blobs for every keystroke is a non-starter at this scale. Instead, indexing runs asynchronously off the same event that triggers mailbox delivery.

```mermaid
sequenceDiagram
    participant M as Mailbox service
    participant Q as Indexing queue
    participant I as Indexer worker
    participant S as Search index (per-user shard)
    M->>Q: Emit index-me event with message ref
    Q->>I: Dequeue event
    I->>I: Fetch body, tokenize, extract terms
    I->>S: Write postings to user's index shard
```

Each user's search index is its own shard — per-user inverted indexes rather than one giant global index — since email search is almost always scoped to "my mailbox," so a shared global index buys nothing but adds blast radius. The lag between "delivered" and "searchable" is a genuine trade-off: a user can briefly see a message in their inbox before it appears in search, typically milliseconds to a couple of seconds, longer during backlog — acceptable for not blocking delivery on index writes.

**Threading** groups messages using `In-Reply-To` / `References` headers when present and honest, falling back to normalized subject line plus participant set, since a meaningful share of real-world mail has missing or incorrect threading headers. The thread ID is assigned at delivery time and stored in metadata, so listing a thread is a metadata-only read.

**Sync protocols** matter because users access mail from more than one client. IMAP's `IDLE` lets a client hold a connection open and get a near-instant push the moment new mail arrives, instead of polling. For web and mobile, the equivalent is a pub/sub layer: the mailbox service publishes a "new mail" event, a fan-out service looks up registered connections/push tokens, and delivers a WebSocket push or a mobile push carrying just a wake-up signal.

**Reliability and multi-DC:** metadata writes need synchronous replication within a region and asynchronous replication across regions for disaster recovery — synchronous cross-region replication on every write isn't viable at this volume. A mailbox is homed to a primary region for steady-state traffic; a secondary region holds a lagged replica promotable on regional failure, accepting a small reconciliation window afterward. Outbound MTA workers are stateless and run active-active with no coordination beyond the shared queue.

## Trade-offs

| Approach | Latency | Complexity | Cost | Consistency | Ops burden |
|---|---|---|---|---|---|
| Own inbound MTA + reputation program | Low, once warmed up | High — years of tuning | High (IP pools, monitoring, abuse) | N/A | High — 24/7 deliverability ops |
| Managed inbound/outbound relay | Slightly higher, provider-dependent | Low | Pay-per-message | N/A | Low |
| Sync cross-region replication | Higher write latency | High | High (bandwidth, coordination) | Strong | Medium-high |
| Async replication + regional homing | Low local writes | Medium | Lower | Eventual, bounded lag | Medium |
| Global search index (one index) | Simpler cross-user query (rarely needed) | Higher — hot shard risk | Lower shard count, bigger blast radius | N/A | Medium-high |
| Per-user search index shards | Consistent per-user latency | Lower per-shard complexity | Slightly more shard overhead | N/A | Lower, easier deletion |
| Bodies inline in metadata DB | Fewer round trips | Low initially, breaks at scale | Very high (DB storage is pricey) | Strong | High once DB bloats |
| Bodies in object storage | One extra fetch | Medium (two systems) | Much lower | Pointer consistency needed | Medium |

Every row trades latency or complexity for a large reduction in cost or operational fragility at scale — the "obvious" simple choice (inline bodies, one global index, synchronous everything) is fine at demo scale and falls over at the scale this lesson describes.

## Failure Modes and Pitfalls

- **Treating deliverability as someone else's problem.** Teams that nail throughput but ignore IP warmup and complaint monitoring find password resets silently spam-foldered — no error anywhere, since the SMTP transaction succeeded.
- **Blocking SMTP acceptance on synchronous scanning.** This causes sending MTAs to time out and retry, duplicating messages and burning ingestion capacity re-processing accepted work.
- **Storing attachments in the metadata database "to keep it simple."** The most common reason a database bill and backup times explode; migrating later means a painful backfill.
- **Assuming `250 OK` means the message reached the inbox.** It only means the receiver accepted responsibility for further processing — it can still land in spam or bounce later.
- **Sharding metadata by message ID instead of mailbox ID.** This scatters one user's mail across every shard, turning "list my inbox" into scatter-gather instead of a single-shard scan.
- **Ignoring bounce and complaint feedback loops.** A system that doesn't process these signals degrades its own reputation until deliverability quietly collapses.
- **Building search as a synchronous side-effect of delivery.** This couples delivery latency to indexing latency, so a backlog delays the user seeing new mail at all.

## Real-World Systems

Gmail is known publicly for running spam and phishing classification as a multi-stage pipeline combining reputation signals, content analysis, and ML models, favoring precision on the "block it" decision given the asymmetric cost of a missed phishing email versus an over-filtered newsletter. Google has also published on driving industry-wide SPF/DKIM/DMARC adoption, treating sender authentication as foundational rather than optional.

Microsoft's Exchange Online / Outlook.com stack publicly documents a layered filtering approach — connection filtering, content filtering, post-delivery attachment detonation in sandboxed environments — the same "cheapest checks first" philosophy covered in the receiving-path deep dive.

Amazon SES exemplifies the "managed relay" side of the trade-off table: it manages IP reputation and warmup for customers and publishes bounce/complaint rates back through a feedback mechanism.

## Interview Q&A

**Q: Why not store the message body and metadata together in one row?**
A: Attachments dominate storage volume by two to three orders of magnitude over metadata, and object storage is far cheaper per byte. Mixing them means backups and index operations on the metadata store move attachment-sized bytes they don't need to, slowing the queries you run constantly.

**Q: How do you guarantee a message isn't lost between SMTP acceptance and mailbox delivery?**
A: Durably persist it to a replicated queue before returning `250 OK`, and only drop it once the mailbox service confirms both the metadata write and the object-storage write succeeded. The acknowledgment is a promise, so it must not be issued before the data is safe.

**Q: Why is search an asynchronous pipeline instead of synchronous with delivery?**
A: Indexing is comparatively expensive and can lag under load; coupling it to delivery would mean a slow indexer delays the user seeing new mail at all, worse than a brief window where mail is visible but not yet searchable.

**Q: What happens if a recipient's mail server is temporarily down?**
A: The outbound MTA treats connection failures and 4xx responses as soft failures and retries with exponential backoff over a bounded window (commonly 24-72 hours), then bounces back to the sender rather than retrying indefinitely.

**Q: How do you fairly support a 50-message mailbox and a 500,000-message mailbox on the same sharded store?**
A: Partition by mailbox ID so each user's load is isolated to its own shard capacity; an outlier mailbox can get its own dedicated shard as a rebalancing operation, not a redesign.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| MTA | "The mail server" as one monolithic thing | Mail Transfer Agent — relays mail between servers via SMTP; systems typically run separate inbound and outbound MTA fleets with different tuning |
| MX record | Just "the server address for email" | A DNS record specifying which mail servers accept email for a domain, with priority ordering for failover |
| SPF | Proves a message wasn't spoofed | A DNS record listing IPs authorized to send for a domain; it authenticates the sending server's IP, not message content or the visible From header |
| DKIM | Encrypts the message | A cryptographic signature over headers/body verified via a DNS public key; proves integrity and origin authorization, not confidentiality |
| DMARC | A stronger, independent auth check | A policy layer atop SPF and DKIM telling receivers what to do on failure (none/quarantine/reject) and enabling reporting; adds no cryptographic check of its own |
| Bounce | Any delivery failure notification | An automated non-delivery report; a *hard* bounce is permanent (5xx) and a *soft* bounce is temporary (4xx, retryable) — conflating them wastes retry budget or gives up too early |
| IMAP IDLE | A polling interval setting | An IMAP extension letting a client hold a connection open so the server can push new-mail notifications instantly, avoiding polling |
| Mailbox sharding | Splitting messages evenly across servers | Partitioning storage so all data for a given mailbox is co-located, making single-user queries single-shard rather than scatter-gather |
| IP warmup | A one-time setup step | A gradual, sustained ramp of sending volume from a new IP over weeks, monitored against bounce/complaint thresholds, before providers extend full trust |

## Further Reading

- [RFC 5321 — Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — the SMTP spec; skim for the reply-code semantics used throughout the sending-path deep dive.
- [RFC 7208 — Sender Policy Framework (SPF)](https://www.rfc-editor.org/rfc/rfc7208) — the canonical SPF spec.
- [RFC 6376 — DomainKeys Identified Mail (DKIM) Signatures](https://www.rfc-editor.org/rfc/rfc6376) — the DKIM signing and verification spec.
- [DMARC.org — Overview](https://dmarc.org/overview/) — an accessible explanation of how DMARC composes SPF and DKIM results into policy.
- [Google Postmaster Tools documentation](https://support.google.com/mail/answer/9981691) — Google's public guidance on reputation signals it evaluates for inbox placement.
- [AWS — Amazon SES: Best Practices for Sender Reputation](https://docs.aws.amazon.com/ses/latest/dg/best-practices.html) — practical IP-warmup and complaint-rate guidance from a managed sending provider.
- [Dovecot documentation](https://doc.dovecot.org/) — reference for how a widely deployed open-source IMAP server implements sync semantics.
- [RFC 3501 — Internet Message Access Protocol (IMAP4rev1)](https://www.rfc-editor.org/rfc/rfc3501) — the IMAP protocol spec, background for the sync deep dive.
