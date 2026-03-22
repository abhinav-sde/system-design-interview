# Step 3 → Estimate Scale

## Goal
Estimate capacity for Dropbox (Global Scale)

## Storage Estimation (Blob Data)

### Usage Patterns
- **Users:** 500 Million.
- **Avg Storage:** 10 GB (Free + Paid mix).
- **Total Storage:** 500M * 10 GB = **5 Exabytes (EB)**.
- **Replica Multiplier:** 3x (Erasure coding usually 1.5x, but let's assume raw replication for simplicity).
- **Raw Storage:** 15 EB.
- *Insight:* This is too big for standard file systems. Needs Object Storage (S3/GCS).

## Metadata Estimation (The Real Bottleneck)

### File Objects
- **Files per User:** 1000 files avg.
- **Total Files:** 500M * 1000 = **500 Billion Files**.
- **Metadata Row:** `ID, Name, ParentID, Checksum, Size, CreatedAt`.
- **Row Size:** 200 Bytes.
- **DB Size:** 500B * 200B = **100 TB** of Metadata.
- *Problem:* A 100TB MySQL table is unmanageable.
- *Solution:* Database Sharding + "Cold Metadata" archiving.

## Throughput Estimation

### QPS
- **Active Users:** 50M daily.
- **Sync Ops:** Avg user changes 50 files/day.
- **QPS:** (50M * 50) / 86400 ≈ **30,000 QPS** (Metadata writes).
- **Bandwidth:**
  - Avg upload: 5 MB/day/user.
  - Ingress: 50M * 5 MB = 250 TB/day ≈ **23 Gbps**.
  - Peak Ingress (9 AM): 50 Gbps.

## Cache Needs

### Block Cache
- Hot files (Recently uploaded/shared).
- 1% of files are "Hot".
- Cache Size: 1% of 5 EB = **50 PB**. (Still too big for simple Redis).
- *Strategy:* Only cache "Shared Link" files on Edge CDN. Personal files go direct to S3.

## Output Checklist

✔ **Storage:** 5 Exabytes (Blob scaling)  
✔ **Metadata:** 500 Billion rows (DB Sharding required)  
✔ **QPS:** 30k Write QPS for Metadata  
✔ **Caching:** CDN strategy for Shared vs Personal files
