# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Video Platform

## 1. Streaming Protocol: HLS vs DASH vs MP4

### Option A: Progressive MP4 (Single file)
**Pros:** Simple.
**Cons:** Wastes bandwidth (downloads huge file even if user stops watching). No adaptive quality (buffering on slow networks).

### Option B: HLS (HTTP Live Streaming) - (Chosen)
**Pros:** Adaptive Bitrate (ABR). Industry standard (Apple). Works on iOS/Android.
**Cons:** Higher latency (chunk sizes), more files to manage.

**Verdict:** HLS (or DASH) is mandatory for mobile experience to prevent buffering.

## 2. Recommendation: Real-time vs Batch

### Option A: Batch Pre-computation
*Mechanism:* Calculate "For You" feed once per night.
**Pros:** Simple serving (just read from DB).
**Cons:** Feed gets stale. Doesn't react to current session (e.g., I just watched 5 cat videos, show me more cats NOW).

### Option B: Real-time Inference (Chosen)
*Mechanism:* Re-rank feed on every swipe.
**Pros:** Highly addictive/engaging. Recovers quickly if user gets bored.
**Cons:** Extremely expensive (Inference cost). Latency budget is tight.

## 3. Storage Tiering: Hot vs Cold

### Decision: Multi-Tier Storage
- **Hot (CDN):** Viral/New videos (Last 7 days).
- **Warm (S3 Standard):** Regularly viewed.
- **Cold (Glacier/S3 IA):** Old videos with < 10 views/month.
- **Tradeoff:** Latency vs Cost. Cold videos might take 1-2s longer to start (retrieval penalty), but saves millions in storage fees.

## 4. Content Moderation: Async vs Sync

### Option A: Synchronous (Block Upload)
**Pros:** No bad content ever reaches platform.
**Cons:** User waits 5 mins to post. Frustrating.

### Option B: Asynchronous + Shadow Ban (Chosen)
**Pros:** "Instant" upload experience.
**Mechanism:** 
1. Let user upload.
2. Video is "Processing".
3. AI scans background.
4. If suspicious -> Flag for Human Review.
5. While reviewing -> Video is visible ONLY to Creator (Shadow ban).

## 5. Comment Storage: SQL vs NoSQL

### Option A: SQL (Adjacency List)
**Pros:** Recursive queries.
**Cons:** Comments on viral videos (1M+ comments) kill SQL DBs.

### Option B: Graph DB (Neo4j)
**Pros:** Deep nesting depth.
**Cons:** Expensive to host.

### Option C: NoSQL Document (MongoDB) - (Chosen)
**Pros:** Store "Page of Comments" as a document. Fast reads.
**Schema:** Denormalize top 3 replies into parent comment.

## 6. Global Distribution: Multi-CDN

### Decision: Aggregator Strategy
Don't rely on just one CDN (e.g., CloudFront).
Use a **Traffic Director** (e.g., NS1) to route users:
- User in Asia -> Akamai
- User in US -> CloudFront
- **Tradeoff:** Complexity in config vs Reliability/Speed.

## Output Checklist

✔ **Streaming:** HLS chosen for ABR  
✔ **Recs:** Real-time inference for engagement  
✔ **Storage:** Tiering strategy for cost  
✔ **Safety:** Async moderation flow  
✔ **Comments:** NoSQL for scale  
✔ **CDN:** Multi-vendor strategy
