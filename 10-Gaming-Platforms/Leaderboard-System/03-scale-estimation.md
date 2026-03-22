# Step 3 → Estimate Scale

## Goal
Estimate capability for Global High Scores

## Storage Estimation

### Entry Size
- **UserID:** UUID (16 bytes) or Int64 (8 bytes). Let's use 64-bit Int.
- **Score:** Float/Int (8 bytes).
- **Overhead:** Skip List pointers (Redis `zset` overhead ~ 50 bytes/item).
- **Total:** ~70 bytes per user.

### Capacity
- **10 Million Users:** 700 MB.
- **1 Billion Users:** 70 GB.
- **Conclusion:** 10M fits in a single Redis Instance (AWS ElastiCache small node). 1B requires sharding.

## Throughput Estimation

### Single Redis Node
- **Ops/Sec:** Redis handles ~100k ops/sec on single thread.
- **Load:** 50k writes + 500k reads.
- **Bottleneck:** A single node *cannot* handle 550k ops/sec mixed.
- **Solution:**
  - **Reads:** Read Replicas (Scale out).
  - **Writes:** Sharding? Sharding a `zset` destroys global ranking. (Hard problem).

## Bandwidth
- **Payload:** Minimal (IDs and numbers). Bandwidth is not the bottleneck. CPU/Memory IOPS is.

## Seasonality
- **Resets:** End of month implies deleting/archiving 100M rows.
- **Operation:** `RENAME current_lb prev_season_lb` (Atomic, fast).

## Output Checklist

✔ **RAM:** 10M users = 700MB (Manageable)  
✔ **Bottleneck:** Redis single-thread limit vs 550k ops/sec  
✔ **Scaling:** Read Replicas for Scale, Write sharding complexity identified  
✔ **Resets:** Atomic rename strategy
