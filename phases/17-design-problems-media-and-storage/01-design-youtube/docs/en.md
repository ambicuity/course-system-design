# Design YouTube

## The Problem

You've been asked to design a video-sharing platform: creators upload footage, the system has to make it playable on everything from a five-year-old Android phone on a spotty 3G connection to a 4K television on gigabit fiber, and viewers expect the play button to respond in well under a second. Said out loud, it sounds solved — "just store the file and serve it back" — but almost none of the real difficulty lives in that sentence. It lives in everything the sentence hides.

The hard part isn't storing bytes; object storage at exabyte scale is a commodity. The hard part is that one uploaded file has to become dozens of derived artifacts — resolutions, bitrates, codecs for different device generations, thumbnails, captions — and that transformation has to run reliably across a worker fleet without losing anyone's upload, without burning compute re-encoding things nobody watches, and fast enough that a creator doesn't give up before the video goes live. Then you have to move bytes from an origin store to a phone in Jakarta and a laptop in Lisbon at a rate that never stalls the buffer, over a global cache network, without the egress bill bankrupting the company — bandwidth, not storage, is usually the dominant cost line for a video platform at scale.

Layer on a moderation pipeline that inspects content before or after it goes live, a metadata and search system answering "what videos match X" over billions of rows, and a view counter that has to survive bot traffic — and you see why "design YouTube" is a canonical hard interview problem. It isn't hard because any one piece is exotic; it's hard because it's a pipeline with many stages, each with its own failure mode and latency/consistency budget, composing into something that feels instantaneous to a viewer who has no idea any of this exists.

## Requirements and Scope

### Functional requirements

- Creators can upload video files up to a generous size cap (8 GB / 4 hours as our working limit).
- Uploaded video is transcoded into multiple resolutions/bitrates and made available for adaptive streaming.
- Viewers can browse, search, and play video with minimal startup delay and smooth quality adaptation.
- Basic social features: likes, comments, subscriptions, view counts.
- Creators can see analytics (views, watch time) with some acceptable lag.
- Content passes through an automated safety/moderation check before or shortly after publishing.

### Explicitly out of scope (say this out loud in an interview)

- Live streaming (different architecture — no transcode-after-upload step, inverted latency budgets).
- Monetization/ad-serving logic.
- Recommendation ranking model internals (we'll touch the interface, not the ML).
- DRM and paid-content licensing.

### Nonfunctional requirements, with our own numbers

| Property | Target | Why this number |
|---|---|---|
| Upload availability | 99.9% | Failed uploads are the worst first impression for creators |
| Playback start latency (P95) | < 800 ms to first frame | Below the threshold where users perceive "lag" |
| Playback rebuffer ratio | < 0.5% of watch time | Industry-competitive smoothness |
| Transcoding turnaround (P50) | < 5 min for a 10-min 1080p upload | Fast enough creators don't think it's broken |
| Durability of stored video | 11 nines | Master copies are irreplaceable |
| Read:write ratio | roughly 10,000:1 | Video is consumed vastly more than produced |
| Global availability | multi-region, active-active reads | One region's outage shouldn't kill playback everywhere |

### Scoping questions worth asking out loud

- Do we need live streaming, or is this strictly video-on-demand?
- What's the max upload size/length, and do we support 4K/HDR source material?
- Is global reach required day one, or can we start single-region and design for expansion?
- How fresh does the view counter need to be — exact, or "eventually consistent within a minute"?
- Do we own moderation policy, or just the pipeline hook calling an existing classifier?
- Do original source files get deleted after transcoding, or kept for future re-encodes?

## Back-of-the-Envelope

**Worked example — traffic and storage, from a made-up but plausible platform:**

Assume 1.5 billion monthly active viewers and 4 million daily active uploaders.

Uploads:
- 4,000,000 uploads/day → 4,000,000 / 86,400 ≈ **46 uploads/sec average**, peak at 5x ≈ **230 uploads/sec**.
- Average uploaded file: 250 MB. Raw ingest/day: 4,000,000 × 250 MB = **1 PB/day**.

Transcoding storage multiplier:
- Each source gets re-encoded into roughly 6 renditions (240p through 1080p plus audio) at a blended combined size of ~40% of the original (lower resolutions are tiny, higher ones bigger, and modern codecs buy back space).
- Derived storage/day ≈ 1 PB × 0.4 = **0.4 PB/day**, plus we keep the 1 PB/day of originals for future re-encodes → **~1.4 PB/day** total.
- Over a year: 1.4 PB × 365 ≈ **511 PB/year**, before cold-tiering. This is why platforms aggressively move old, rarely watched originals to archival storage.

Viewing traffic (the number that actually drives the budget):
- 1.5B viewers × 15 minutes average watch time/day = 22.5 billion watch-minutes/day.
- Average concurrent streams ≈ 22.5B / 1,440 minutes-per-day ≈ **15.6 million**; peak-hour concurrency runs 2-3x that, so budget **~35-45 million concurrent streams at peak**.
- At an average bitrate of 3 Mbps: 40,000,000 × 3 Mbps = **120 Tbps of peak egress bandwidth**.

That last number should make you sit up: 120 Tbps is roughly the scale of a mid-size ISP's entire backbone. No single-region origin serves that — it's *why CDN edge placement is a structural requirement, not an optimization*. More in the CDN deep dive below.

**Worked example — QPS for metadata reads:**
- Every playback start triggers roughly 3 metadata reads (video info, channel info, recommendation seed).
- At 40M concurrent streams with an 8-minute average session, session starts/sec ≈ 40,000,000 / (8×60) ≈ **83,000/sec**, times 3 reads ≈ **~250,000 metadata reads/sec** at peak — no relational database answers that directly without an aggressive cache layer absorbing most of it.

## High-Level Architecture

The system splits cleanly into an **upload/processing pipeline** (write-heavy, latency-tolerant, correctness-critical) and a **playback path** (read-heavy, latency-intolerant, cache-everything). Keeping these two paths physically and operationally separate is the single most important architectural decision in this design.

```mermaid
flowchart LR
  U["Creator client"] -->|"resumable upload"| GW["Upload gateway"]
  GW --> OBJ["Object storage (originals)"]
  GW --> Q["Transcode job queue"]
  Q --> WF["Transcoding worker fleet"]
  WF --> DERIV["Object storage (renditions)"]
  WF --> META["Metadata service"]
  DERIV --> CDN["CDN edge network"]
  META --> CDN
  V["Viewer client"] -->|"manifest + segment requests"| CDN
  CDN -->|"cache miss"| ORIGIN["Origin / packaging service"]
  ORIGIN --> DERIV
  V -->|"search/browse"| API["Metadata + search API"]
  API --> META
  WF --> MOD["Moderation pipeline"]
  MOD --> META
```

A creator's client uploads in chunks directly to an upload gateway, which streams bytes to durable object storage and enqueues a transcoding job — the gateway does no encoding itself; it's a thin, horizontally scalable front door. A fleet of transcoding workers pulls jobs off the queue, reads the source object, and produces the rendition set plus thumbnails; each output lands in object storage and a metadata row moves from "processing" to "ready." In parallel, a moderation pipeline inspects decoded frames/audio and can flip the video to "under review" or "rejected" independent of transcoding status. On the read side, viewer clients never talk to origin storage directly — they request a manifest and then segments from the CDN edge, which only reaches back to origin on a cache miss. Metadata and search queries go through a separate API tier backed by caches in front of a sharded database, the tier that must survive the 250K reads/sec computed above.

## Deep Dives

### Upload path: resumable chunked upload with pre-signed URLs

A naive "POST the whole file" upload fails constantly at real file sizes — a 2 GB upload over a flaky mobile connection has a high chance of dying partway through, and restarting from zero is miserable. The fix is a resumable, chunked protocol:

1. Client asks the upload gateway to *initiate* an upload, sending file size and a content hash. The gateway opens a session and, critically, does not proxy the chunks itself — it returns a set of **pre-signed URLs**, one per chunk, letting the client `PUT` each chunk directly to object storage.
2. The client uploads chunks (say, 8 MB each) in parallel or sequentially, retrying any failed chunk independently of the others.
3. Once all chunks succeed, the client calls a *complete* endpoint; the gateway verifies checksums and part counts against object storage's multipart-upload API, then enqueues the transcode job.

Pre-signed URLs matter for two reasons: they take the application server out of the data path entirely (it never touches the multi-gigabyte payload, only small control-plane calls), and each URL is scoped to one object key, a short expiry, and a single HTTP verb — so a leaked URL is a bounded, temporary risk rather than a standing credential.

```mermaid
sequenceDiagram
  participant C as Client
  participant G as Upload gateway
  participant S as Object storage
  participant Q as Job queue

  C->>G: Initiate upload (size, hash)
  G->>S: Create multipart upload
  G-->>C: Session id + pre-signed chunk URLs
  loop each chunk
    C->>S: PUT chunk directly
    S-->>C: Chunk ETag
  end
  C->>G: Complete upload (chunk ETags)
  G->>S: Verify and finalize multipart upload
  G->>Q: Enqueue transcode job
  G-->>C: Upload accepted, processing started
```

### Transcoding as a DAG of tasks

Treat a single upload as a small workflow graph, not one monolithic job. A monolithic "transcode everything" task is slow — nothing else can start until it finishes — and a single failure anywhere forces a full restart. A DAG lets independent branches run in parallel and lets you retry only the piece that failed.

```mermaid
flowchart TD
  A["Ingest + validate source"] --> B["Split into GOP-aligned segments"]
  B --> C1["Encode 240p"]
  B --> C2["Encode 480p"]
  B --> C3["Encode 720p"]
  B --> C4["Encode 1080p"]
  A --> D["Extract thumbnails"]
  A --> E["Extract audio track"]
  C1 --> F["Assemble + package manifests"]
  C2 --> F
  C3 --> F
  C4 --> F
  E --> F
  F --> G["Publish rendition set"]
  D --> G
```

Splitting the source into segments aligned on keyframes (GOP boundaries) lets each segment encode independently and in parallel — a 40-minute video sliced into 20 two-minute chunks encodes across 20 machines, cutting wall-clock turnaround roughly proportionally. A queue, not direct RPC, sits between every stage: workers pull tasks, and a task that crashes mid-encode is simply redelivered after a visibility timeout instead of taking down the whole job. The "assemble" step fires only once every sibling encode task reports done — a fan-out/fan-in countdown latch, typically a row per task in a jobs table that a scheduler polls for all-siblings-complete.

**Worked example — turnaround budget:** encoding 1080p runs roughly 2-4x real-time on a fast preset (a 10-minute video takes 2.5-5 minutes on one worker). Split into 10 parallel segments across 10 workers, that rendition finishes in roughly 15-30 seconds of wall clock plus fixed scheduling overhead — comfortably inside our 5-minute P50 target even with other renditions encoding concurrently.

### Adaptive bitrate streaming: HLS/DASH manifests and segments

Once renditions exist, the viewer's player needs to switch between them smoothly as available bandwidth changes — nobody wants a video that either buffers constantly at 1080p or stays stuck at 240p on a strong connection. The standard answer is **adaptive bitrate streaming**: the video is packaged as short segments (2-6 seconds each) at every rendition, plus a manifest file that lists what's available.

A simplified HLS-style master manifest looks like this:

```
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=426x240
240p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2800000,RESOLUTION=1280x720
720p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
1080p/playlist.m3u8
```

The player downloads the master manifest once, measures actual throughput on each segment it fetches, and picks the next segment's rendition from a rolling bandwidth estimate — stepping down a rung if throughput falls, stepping up once comfortably above the current rung's bitrate for a few segments. This is entirely client-side; the server's only job is having every rendition's segments ready and addressable. DASH is the same idea with an XML manifest (MPD) instead of HLS's playlist — functionally interchangeable, and many platforms serve both since Apple historically requires HLS.

### CDN strategy and cost levers

Given the 120 Tbps egress estimate above, serving every byte from your own origin is a non-starter — you'd need a footprint comparable to a national ISP. The standard move is a **tiered CDN**: a small number of regional origin clusters behind a much larger edge cache network, where most requests are served from an edge node near the viewer and never touch origin.

The lever that actually controls cost is *cache hit ratio*, driven by content popularity being extremely skewed — a small fraction of videos account for most views:

- Popular videos should be **pushed proactively** to edge nodes in regions where they're trending, rather than waiting for a cold-cache miss.
- Long-tail videos shouldn't be cached at every edge — that wastes storage on content nobody nearby wants. Serve those from a smaller set of regional origins, accepting slightly higher latency for the rare viewer.
- Origin-to-edge egress is the expensive hop; edge-to-viewer egress is cheap thanks to bulk peering. The metric to obsess over is **origin offload percentage** — every point of improvement multiplies savings on the origin bandwidth bill.
- For sudden spikes, platforms use **request collapsing**: 500 edge nodes missing on the same segment in the same second should produce one origin fetch, not 500, with the rest served from that single response.

### Metadata service, view counting, and moderation hooks

The metadata service is a conventional sharded relational or wide-column store — shard by video ID or channel ID, since almost every read pattern is scoped to one of those keys. Search (full-text over titles/descriptions/tags) is a separate concern: a dedicated inverted-index system kept in near-real-time sync via change-data-capture, rather than making the primary datastore serve fuzzy text search too.

View counting deserves its own note because the naive `UPDATE videos SET views = views + 1` collapses under real load — every playback locking the same row for a popular video creates massive write contention. The fix is to **batch counts in a fast local structure** and periodically flush aggregated deltas: each server accumulates increments for a few seconds, publishes `(video_id, delta)` pairs to a stream, and a downstream aggregator sums and writes rolled-up counts every 10-30 seconds. This also gives a checkpoint to filter fraudulent inflation before it reaches the durable counter, and it's why real view counts visibly lag by tens of seconds — an intentional trade-off, not a bug.

Moderation hooks in as a parallel consumer of the same upload event that triggers transcoding, so it never blocks legitimate uploads or wastes compute finishing an encode for content about to be rejected. A fast automated classifier (hash-matching plus an ML policy classifier) can reject or flag within seconds to minutes; low-confidence cases route to human review while the video stays playable when confidence is high it's fine. Rejection needs to be a clean state transition the metadata service supports natively, not an afterthought bolted onto search indexing.

### Error handling across the pipeline

Every stage needs an explicit failure story — "the encode failed" is routine at this scale, not rare.

- **Upload chunk failure:** client retries that single chunk; the session tolerates partial completion until an expiry window, so a user can resume tomorrow.
- **Transcode task failure:** the queue redelivers after a visibility timeout; after N retries, the task goes to a dead-letter queue and the video is marked "processing failed" with a support-visible reason, not stuck silently.
- **Partial rendition failure:** if 1080p fails but 240p-720p succeed, publish what's ready and retry the missing rendition async — 720p beats nothing while the whole job stalls.
- **CDN origin overload:** origin sheds load by serving long-tail requests a backoff response before it falls over, protecting its ability to refill the popular content that keeps edge caches full.

## Trade-offs

| Approach | Latency to first frame | Complexity | Storage/bandwidth cost | Consistency | Ops burden |
|---|---|---|---|---|---|
| Encode all renditions before publishing | Higher — waits for full DAG | Single publish event | Same total storage | Fully ready or not | Low — one state machine |
| Progressive publish (lowest rendition first, backfill rest) | Lower — watchable almost immediately | Per-rendition state tracking | Same storage, spread over time | Per-rendition readiness | Higher — partial-state bugs |
| Transcode on upload (eager) | N/A, pre-computed | Pays compute for unwatched videos | Higher — encodes everything | N/A | Lower — no runtime decode path |
| Transcode on first request (lazy) | Much higher for first viewer | Pays compute only for watched content | Lower — skips long tail | Must cache after first computation | Higher — needs request coalescing |
| CDN caches everything everywhere | Best latency, uniformly | N/A | Very high — edge full of cold content | N/A | Low logic, high cost |
| CDN caches popularity-weighted subset | Slightly worse for long-tail | N/A | Much lower — pays only for hot content | N/A | Higher — needs eviction policy |
| Strong-consistency view counter | N/A | N/A | High write amplification | Immediately accurate | Low logic, poor scalability |
| Batched, eventually-consistent counter | N/A | N/A | Cheap, scales linearly | Lags seconds-to-minutes | Slightly higher — needs aggregation |

The through-line: almost every "better latency/consistency" choice trades directly against cost or ops complexity, and at this scale cost wins more often than intuition suggests — a stale view count or delayed 4K rendition is invisible to users; a doubled bandwidth bill is not invisible to whoever signs the checks.

## Failure Modes and Pitfalls

- **Treating transcoding as a single atomic job.** The common interview mistake: describing it as "the server converts the video" in one step. It's really a DAG of independent, retryable units — model it that way or you can't explain what happens when one rendition fails.
- **Forgetting view counting can't be a synchronous row increment at scale.** The fastest way to reveal you haven't thought about hot-row contention.
- **Assuming CDN means "cache everything everywhere."** Caching cold long-tail content at every edge wastes storage without moving the cost needle, since most of the bandwidth bill comes from the popular fraction of content.
- **Ignoring partial-failure states in the metadata model.** A video that's "video ready, audio failed" needs first-class states, not a boolean `is_ready` flag — otherwise videos get stuck in limbo with no way to diagnose why.
- **Underestimating re-encoding cost when codecs change.** When a platform adopts a more efficient codec, every historical video is a re-encode candidate — at hundreds of petabytes, that's a multi-year background job, easy to forget in an estimate.
- **Not rate-limiting upload abuse.** Pre-signed URLs need short expiries and per-account quotas, or they become a vector for scripted mass uploads that fill storage or evade moderation.
- **Search index drifting from the metadata store.** If the CDC pipeline feeding search falls behind, results silently go stale — this needs its own lag monitoring, separate from the primary database's health checks.

## Real-World Systems

YouTube's engineering work has described **Vitess**, the horizontal sharding layer built in-house to scale MySQL for metadata and later open-sourced as a CNCF project — a real instance of the shard-by-key pattern above.

Netflix has published extensively on **Open Connect**, its purpose-built CDN, including placing appliances inside ISP networks and pre-positioning popular content onto them off-peak — proactive edge placement rather than pure reactive cache-miss fills.

Twitch and other live platforms have discussed transcoding fleets built on dedicated hardware encoders and horizontally scaled worker pools consuming from job queues, echoing the fan-out DAG pattern here, though live transcoding adds a real-time constraint on-demand transcoding doesn't have.

Meta has published on tiered storage for video and photo assets, automatically moving cold content to cheaper storage classes — directly analogous to the storage-growth pressure our math surfaces.

Cloudflare, Akamai, and Fastly's engineering blogs document request collapsing for sudden demand spikes on one hot object — the general practice referenced in the CDN deep dive.

## Interview Q&A

**Q: Why split video into segments before encoding instead of encoding the whole file as one task?**
Splitting parallelizes encoding across many workers, so turnaround scales down with worker count instead of single-machine throughput. It also isolates failures — losing one segment's encode means retrying only that segment, not the whole video.

**Q: How would you reduce storage cost for rarely watched videos?**
Track access frequency and demote cold originals/renditions to a cheaper, higher-latency tier, re-promoting on demand. You can also skip eagerly generating the highest-resolution renditions for low-popularity uploads and produce them lazily on first request.

**Q: How do you keep view counts from being trivially gameable by bots?**
Don't count purely client-side; require server-observed playback signals, rate-limit and dedupe by client fingerprint within short windows, and treat the count as a fraud-filtered aggregate. That filtering window is also why counts lag slightly — an intentional trade-off.

**Q: What happens if a viewer's network degrades mid-playback?**
The player's ABR logic detects falling segment throughput and requests the next segment from a lower rendition, stepping quality down smoothly instead of the buffer running empty. The intelligence is entirely client-side against a rendition set already prepared.

**Q: Why not transcode on-demand the first time someone requests a video, to save compute on unwatched uploads?**
That's the lazy-transcode trade-off — it works, but the first viewer eats a multi-minute cold-start delay, and you need request coalescing so simultaneous first-viewers don't trigger redundant encodes. Most platforms compromise: eager-encode common renditions, lazily generate rarer ones.

**Q: How would you shard the metadata database?**
By video ID or channel ID, since nearly every query is scoped to one video or one channel's list — keeping almost all queries single-shard. Cross-shard queries like global search route to a separate search index instead.

**Q: Where does moderation fit relative to publishing — before or after a video goes live?**
Both, on a spectrum of confidence: cheap automated checks run pre-publish and can block immediately; expensive ML classification runs in parallel with transcoding and can pull a video shortly after it's live, with ambiguous cases routed to human review without blocking clean uploads.

**Q: What's the single biggest cost lever in a system like this?**
CDN origin offload ratio. Because bandwidth, not storage, dominates the cost structure at this scale, a few points of improvement in cache hit ratio moves the budget more than almost any other lever.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Transcoding | Converting a video "from one format to another" in one step | Decoding a source video and re-encoding it into target codecs, resolutions, and bitrates, typically as several independent, parallelizable tasks |
| Rendition | Just "a different quality setting" | A specific encoded output at a fixed resolution/bitrate/codec combination, one of several produced per upload |
| Adaptive bitrate streaming (ABR) | The server decides what quality to send | A client-driven scheme where the player measures its own throughput and picks which rendition to fetch next, guided by a manifest |
| Manifest (HLS/DASH) | The video file itself | A text/XML index listing available renditions and segment locations; no video bytes, only pointers |
| GOP (Group of Pictures) | An arbitrary chunk size | A frame sequence starting with a keyframe that decodes independently, the natural boundary for splitting video into parallel-encodable segments |
| Pre-signed URL | A permanent public link to a file | A time-limited, scope-limited URL granting temporary permission for one operation on one object |
| CDN origin offload | How much content the CDN stores | The share of viewer requests served from edge cache without falling through to origin — the primary bandwidth-cost lever |
| Request collapsing | A CDN feature that blocks duplicate requests entirely | Merging simultaneous cache misses for one object into a single origin fetch, serving all waiting requests from that response |
| Eventually consistent counter | A counter that's simply "wrong" or "buggy" | A counter batched and periodically flushed to storage, trading bounded lag for absorbing high write volume without hot-row contention |
| Dead-letter queue | Where failed messages disappear | A holding queue for tasks past their retry budget, so failures get quarantined and inspected instead of retried forever or dropped |

## Further Reading

- [Vitess documentation](https://vitess.io/docs/) — the open-sourced MySQL sharding system originally built to scale YouTube's metadata layer.
- [Netflix Technology Blog: Open Connect](https://netflixtechblog.com/) — Netflix's writing on its purpose-built CDN and content pre-positioning strategy.
- [IETF RFC 8216: HTTP Live Streaming (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — the specification behind the manifest format used in the ABR section.
- [MPEG-DASH guidelines via dashif.org](https://dashif.org/guidelines/) — the DASH industry forum's guidelines, the DASH-side counterpart to HLS.
- [Cloudflare Learning Center: What is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/) — a vendor-neutral primer on edge caching mechanics.
- [FFmpeg documentation](https://ffmpeg.org/documentation.html) — the reference encoder/toolkit whose concepts underlie the transcoding deep dive.
- [AWS Elemental MediaConvert documentation](https://docs.aws.amazon.com/mediaconvert/) — a managed transcoding service whose job model mirrors the DAG pipeline described here.
