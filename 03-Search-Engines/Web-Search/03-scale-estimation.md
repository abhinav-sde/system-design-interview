# Step 3 → Estimate Scale

## Goal
Estimate capacity for a Google-scale system (10B pages)

## Storage Estimation

### 1. Document Store (Raw Content)
- **Total Docs:** 10 Billion documents.
- **Avg HTML size:** 100 KB (including text + metadata).
- **Total Raw Data:** 10B * 100KB = **1 PB (Petabyte)**.
- **Replication (x3):** 3 PB storage required.
- **Compression (HTML):** ~30% size -> **1 PB actual**.

### 2. Inverted Index (The Core)
- **Words per Doc:** Avg 500 unique words.
- **Total Word-Doc Pairs:** 10B * 500 = 5 Trillion postings.
- **Posting Size:** DocID (4 bytes) + Frequency (1 byte) + Position (4 bytes) = ~9 bytes/posting (Uncompressed).
- **Raw Index Size:** 5T * 9 bytes ≈ **45 TB**.
- **Compression constraint:** PForDelta/Varint reduces this by ~4x.
- **Compressed Index:** ~12 TB.
- **Ram Requirement:** Ideally, Tier 1 index fits in RAM.
  - If Tier 1 is 10% of web (1 TB), we need ~20 machines with 64GB RAM each.

## Traffic Estimation

### Query Traffic
- **DAU:** 1 Billion users.
- **Queries/Day:** 5 Billion.
- **QPS:** 5B / 86400 ≈ **58,000 QPS**.
- **Peak QPS:** ~100,000 QPS.

### Crawl Traffic
- Refresh 10B pages every 30 days (avg).
- Pages/Day: 10B / 30 = 333 Million pages/day.
- **Crawl QPS:** 333M / 86400 ≈ **3,800 QPS**.
- **Bandwidth (Crawl):** 3,800 * 100KB = **380 MB/sec**.

## Compute Infrastructure

### Indexers (Batch/Stream)
- Constructing index for 1PB data.
- Need Massive MapReduce/Spark cluster.
- ~1000 nodes for offline processing.

### Query Servers (Online)
- **Sharding Strategy:** Document Partitioning.
- Split 10B docs into 1000 Shards (10M docs/shard).
- **Total Machines:** 1000 shards * 3 replicas = **3,000 Query Nodes**.
- Each node holds ~12GB of Index Data (Fits in RAM).

## Bandwidth Estimation

### Ingress (Crawl)
- 380 MB/sec (Steady high bandwidth).

### Egress (Search Results)
- 60K QPS * 10KB (Result JSON) = 600 MB/sec.
- Manageable.

## Summary Table

| Metric | Value | Constraint |
|--------|-------|------------|
| **Total Docs** | 10 Billion | **High Storage** |
| **Index Size** | 12 TB (Compressed) | Fits in Distributed RAM |
| **Query QPS** | 60,000 | Scatter-Gather Fan-out |
| **Machines** | 3,000+ | Infrastructure Cost |

## Output Checklist

✔ **Corpus Size:** 10B pages  
✔ **Index Calculation:** Detailed posting list math  
✔ **Compute:** Shard estimation (3000 nodes)  
✔ **Bandwidth:** Crawl bandwidth vs Query bandwidth
