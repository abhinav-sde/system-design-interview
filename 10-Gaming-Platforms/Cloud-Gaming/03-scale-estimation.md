# Step 3 → Estimate Scale

## Goal
Estimate capacity for a Global Streaming Service

## Compute Estimation

### GPU Fleet
- **Users:** 1 Million Subscribers.
- **Concurrency:** 10% peak = 100,000 Concurrent Users.
- **Hardware:** 1 User = 1 GPU (mostly). Modern GPUs can do vGPU (Split 1 A100 into 4 instances), but for AAA, usually 1:1.
- **Fleet:** 100,000 GPUs.
- **Cost:** Astronomical. (This is why Stadia struggled).

## Bandwidth Estimation

### Per Stream
- **HD (1080p60):** 15 Mbps.
- **4K (2160p60):** 40 Mbps.
- **Average:** 20 Mbps.

### Aggregate
- 100,000 Users * 20 Mbps = **2 Tbps** constant traffic.
- **Comparison:** Netflix does more, but they use CDN caching. We cannot cache a live game. Every bit is generated fresh.
- **Cost:** Egress bandwidth is the #2 cost after GPUs.

## Storage Estimation

### Game Binaries
- **Library:** 1000 Games * 50 GB = 50 TB.
- **Replication:** Copied to every Edge node (NVMe SSDs).
- **Save Games:** 10MB/user. Trivial storage.

## Latency Zones

### Reach
- To get < 20ms RTT, you need a Data Center within 500 miles.
- **Coverage:** ~30-50 Locations needed to cover US + EU.

## Output Checklist

✔ **Cost:** Massive GPU CapEx and Bandwidth OpEx  
✔ **Throughput:** 2 Tbps of *uncacheable* traffic  
✔ **Geo-Distribution:** 30+ Edge locations requirement  
✔ **Hardware:** 1:1 or 1:4 GPU ratio
