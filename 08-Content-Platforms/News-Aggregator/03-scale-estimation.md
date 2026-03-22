# Step 3 → Estimate Scale

## Goal
Estimate capacity for Reddit

## Storage Estimation

### Posts
- **Posts:** 1M / day.
- **Size:** 2KB (Text + Metadata).
- **Total:** 2GB / day. (Tiny).

### Comments (The real volume)
- **Comments:** 20M / day.
- **Size:** 1KB.
- **Total:** 20GB / day.
- **Yearly:** 7 TB. (Manageable on standard DBs).

### Votes
- **Votes:** 100M / day.
- **Size:** `(UserID, PostID, Value)` = 50 Bytes.
- **Total:** 5GB / day.
- *Insight:* Data size is small. The complexity is in the relationships and read patterns.

## Throughput

### Reads
- 50M DAU.
- Avg 20 mins/day. 50 page views.
- **QPS:** 50M * 50 / 86400 ≈ **30,000 QPS** (Page Loads).
- **API Calls:** Each page load triggers Comment API, Vote API, User API. Total ~100k - 200k QPS.

### Writes
- Votes + Comments + Posts.
- **Avg:** 2,000 QPS.
- **Peak:** 50,000 QPS (During events).

## Feed Computation

### "Home" Feed Fan-out
- User subscribes to 50 communities.
- When query "Home":
  - Aggregate Top 10 from each of 50 communities.
  - Re-rank/shuffle.
  - This is compute intensive on Read.

## Output Checklist

✔ **Storage:** Low storage volume (Text is cheap)  
✔ **QPS:** High Read QPS (30k page loads)  
✔ **Complexity:** Compute-bound Ranking and Aggregation logic identified  
✔ **Bursts:** Peak write QPS considerations
