# Step 3 → Estimate Scale

## Goal
Convert NFR into concrete numbers for Feed Platform (Instagram scale)

## User Traffic Estimation

### Active Users
- **DAU:** 500 Million
- **MAU:** 2 Billion
- **Peak Traffic:** 2x average (evenings/events)

### Requests Per Second (RPS)

**Read RPS (Feed)**
- Users view feed 10 times/day
- Total Views: 500M * 10 = 5 Billion/day
- RPS: 5B / 86400 ≈ **58,000 req/sec**
- Peak Read RPS: ~**116,000 req/sec**

**Write RPS (Posts)**
- 10% of users post daily (2 posts avg)
- Total Posts: 50M * 2 = 100 Million/day
- RPS: 100M / 86400 ≈ **1,150 req/sec**

**Write RPS (Likes/Comments)**
- Avg 20 interactions per user/day
- Total: 500M * 20 = 10 Billion/day
- RPS: 10B / 86400 ≈ **115,000 req/sec**! (Higher than post writes)

## Storage Estimation

### Media Storage (Blob)
- **Photos:** 100M posts * 3 photos/post * 500KB (avg) = 150 TB/day
- **Videos:** 20M posts * 10MB = 200 TB/day
- **Total Media:** 350 TB/day
- **Annual Media:** 350TB * 365 ≈ **125 PB/year** (Petabytes!)

### Metadata Storage (DB)
- **Post Metadata:** 100M posts * 1KB = 100 GB/day
- **Social Graph:** 2B users * 500 follows * 100 bytes = 100 TB status (Existing)
- **Interactions:** 10B likes * 50 bytes = 500 GB/day
- **Annual DB Growth:** (100GB + 500GB) * 365 ≈ **219 TB/year**

## Feed Cache Estimation (Redis)

### Pre-computed Feeds
- Store top 200 post IDs per active user (User Timeline)
- **Post ID:** 8 bytes
- **Entry:** 8 bytes * 200 = 1.6 KB per user
- **Active Users (Hot):** 300M (accessed today)
- **Total Cache:** 300M * 1.6KB ≈ **480 GB RAM**
- With replication/overhead: ~1.5 TB memory cluster (Manageable)

## Bandwidth Estimation

### Egress (Streaming to Users)
- Feed view: 1MB data (images/video chunks)
- 5B views/day * 1MB = 5 PB/day
- **Egress Speed:** 5PB / 86400 ≈ **58 GB/sec**
- **Traffic Cost:** Huge. CDN offload is mandatory (95% cache hit).

## Infrastructure Estimation

### Database Sharding
- **Post DB:** Shard by `post_id` or `user_id`
- **Graph DB:** Shard by `user_id` (Adjacency list)
- **User DB:** Shard by `user_id`

### Cache Clusters
- **Feed Cache:** Redis Cluster (500+ nodes)
- **Social Graph Cache:** Memcached (for fast follow checks)

### Async Workers
- **Fan-out Workers:** Need massive parallelism for celebrity posts.
- **Media Processors:** Encoding/Resizing videos (CPU heavy).

## Summary Table

| Metric | Value | Implications |
|--------|-------|--------------|
| **Write RPS (Posts)** | 1.2K/sec | Low/Easy |
| **Write RPS (Likes)** | 115K/sec | **High** (Needs aggregation) |
| **Read RPS (Feed)** | 60K/sec | **High** (Needs caching) |
| **Storage (Media)** | 125 PB/yr | **Extreme** (Cold storage needed) |
| **Bandwidth** | 58 GB/sec | **Extreme** (CDN critical) |
| **Cache RAM** | ~1 TB | Manageable |

## Output Checklist

✔ **Massive Scale:** 500M DAU / 125 PB storage  
✔ **Throughput Analysis:** Writes (Likes) > Writes (Posts)  
✔ **Cache Sizing:** Feasible (~1TB) for pre-computed feeds  
✔ **Bandwidth:** The primary cost center  
✔ **Sharding:** Required for all data stores
