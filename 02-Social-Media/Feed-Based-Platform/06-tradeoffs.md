# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Feed Platform

## 1. Feed Publishing: Push vs Pull vs Hybrid

### Option A: Pull Model (Calculate on Read)
*Architecture:* When user opens app, query DB for all followees, join posts, sort.
**Pros:** Space efficient (no feed cache). Real-time.
**Cons:** Very slow Read latency. Impossible to scale for users following 1000+ accounts.

### Option B: Push Model (Fan-out on Write)
*Architecture:* Copy post ID to every follower's list on creation.
**Pros:** Crazy fast reads (O(1)).
**Cons:** "Justin Bieber" problem. 100M writes for 1 post causes massive backlog delay.

### Option C: Hybrid (Chosen)
*Architecture:* Push for normal users, Pull for celebrities.
**Pros:** Best of both worlds. Fast reads for 99% of content, stable writes for celebrities.
**Cons:** Complex implementation (Merge logic).

## 2. Database: Relational vs NoSQL (Posts)

### Option A: SQL (PostgreSQL Sharded)
**Pros:** Mature, relational (User <-> Post).
**Cons:** `ORDER BY timestamp` queries over Billions of rows are slow even with indexes. Schema changes are hard.

### Option B: Cassandra/Scylla (Chosen)
**Pros:** Write-optimized. Efficient time-series queries (Clustering keys). Linear scalability.
**Cons:** No JOINs. Finite consistency (eventual).

## 3. Image Delivery: CDN Push vs Pull

### Option A: CDN Pull (Origin Pull) - (Chosen)
*Mechanism:* CDN fetches from S3 on first miss, then caches.
**Pros:** Simple configuration. Automatic cache management.
**Cons:** First user gets higher lag.

### Option B: CDN Push (Pre-warm)
*Mechanism:* Upload media to CDN edge nodes immediately.
**Pros:** Fast for first user.
**Cons:** Expensive. Wasteful if content isn't viewed (e.g., obscure post).

## 4. Likes Counter: Exact vs Approximate

### Option A: Exact Count (Transactional)
`UPDATE posts SET likes = likes + 1 WHERE id = X`
**Pros:** Accuracy.
**Cons:** DB Lock contention on viral posts. Slow.

### Option B: Approximate / Sharded Counters (Chosen)
*Mechanism:* Redis counters or Sharded DB counters (`likes_1`, `likes_2`...). Sum up on read.
**Pros:** Extremely high write throughput.
**Cons:** Read might show "10.1K" when it's actually "10,105".
*Verdict:* User doesn't care about exact delta. Perf > Precision.

## 5. Feed Storage: Redis vs Disk

### Option A: Disk (DB)
**Pros:** Cheap.
**Cons:** Disk I/O latency (ms) vs Memory (µs). Feed scolling feels sluggish.

### Option B: Redis (Memory) - (Chosen)
**Pros:** Sub-millisecond reads. Snappy UX.
**Cons:** Expensive RAM.
*Optimization:* only store **Active Users** (last 7 days). Cold users pull from DB.

## 6. Pagination: Offset vs Cursor

### Option A: Offset (`LIMIT 10 OFFSET 50`)
**Pros:** Simple SQL.
**Cons:** Slow for deep pages. Unstable (if new rows added, offset shifts and shows duplicates).

### Option B: Cursor-Based (`WHERE id < last_id LIMIT 10`) - (Chosen)
**Pros:** Stable. Efficient database seek.
**Cons:** Can't jump to specific page ("Go to page 5").
*Verdict:* Infinite scroll requires Cursor.

## Output Checklist

✔ **Fan-out:** Hybrid model justified  
✔ **DB:** Cassandra vs SQL for infinite writes  
✔ **Counters:** Sharded counters for viral content  
✔ **Storage:** RAM for Hot Feeds, Disk for Cold  
✔ **Pagination:** Cursor over Offset
