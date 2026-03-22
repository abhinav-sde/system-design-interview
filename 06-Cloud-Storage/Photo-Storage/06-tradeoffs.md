# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Photo Storage

## 1. Metadata DB: SQL vs NoSQL

### Option A: SQL (Sharded MySQL)
**Pros:** Flexible queries.
**Cons:** Rigid schema. Manual sharding required for 1 Billion users.
**Flickr's approach:** Sharded MySQL (Ticket servers).

### Option B: NoSQL (Cassandra/Dynamo) - (Chosen)
**Pros:** Natural fit for "Timeline" (Time series). Writes scalable.
**Cons:** Hard to do complex queries ("Show photos where Date=X AND Location=Y").
**Solution:** Use NoSQL for main timeline, Elasticsearch for complex search.

## 2. Thumbnails: On-the-fly vs Pre-generated

### Option A: On-the-fly (Imgix style)
*Mechanism:* User requests `img.jpg?w=200`. Server resizes -> Caches in CDN.
**Pros:** Flexible. No storage cost for thumbnails.
**Cons:** High Latency for first viewer. High CPU cost on read.

### Option B: Pre-generated (Chosen)
*Mechanism:* Generate S/M/L sizes on upload.
**Pros:** Cheap reads (Static file serving). Consistent latency.
**Cons:** Storage overhead (10%). Wasted CPU if photo never viewed.
**Verdict:** Pre-gen is standard for "Personal Gallery" where read pattern is predictable (Users view their own uploads).

## 3. Storage: Object Storage vs Block Storage/Filesystem

### Option A: Distributed File System (HDFS/Haystack)
Facebook uses Haystack/F4. Optimized for small files by packing them into big files.
**Pros:** Fewer inodes. Efficient.
**Cons:** Extremely complex to build/maintain.

### Option B: Cloud Object Storage (S3) - (Chosen)
**Pros:** Infinite scale. solved problem.
**Cons:** "Put" latency can be high (mitigated by async). Expensive API calls.
**Verdict:** For an interview, S3 is the correct answer. For Facebook Engineering, Haystack is the answer.

## 4. Search: Tagging Sync vs Async

### Option A: Sync (Blocking)
Upload -> Analyze AI -> Return "Done".
**Pros:** Product simplicity.
**Cons:** User waits 5 seconds. Bad UX.

### Option B: Async (Eventual) - (Chosen)
Upload -> Return "Done". AI runs 1 min later.
**Pros:** Fast upload.
**Cons:** "I just uploaded a photo of a Cat, why can't I search 'Cat' yet?".
**Verdict:** Acceptable delay.

## Output Checklist

✔ **DB:** Cassandra vs SQL for Timeline data  
✔ **Thumbnails:** Pre-gen vs On-Demand tradeoff  
✔ **Storage:** S3 vs Facebook Haystack mention  
✔ **Search:** Async AI processing justification
