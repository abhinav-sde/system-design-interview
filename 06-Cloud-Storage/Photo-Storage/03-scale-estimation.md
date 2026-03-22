# Step 3 → Estimate Scale

## Goal
Estimate capacity for Google Photos

## Storage Estimation (The Beast)

### Source Data
- **Users:** 1 Billion.
- **Photo Size:** 4 MB avg.
- **Video Size:** 100 MB avg.
- **Upload Rate:** 2 photos/day/user avg (averaged over active/inactive).
- **Daily Writes:** 2B * 4MB = **8 PB/day** (Images) + Video load.
- **Total:** ~10-15 PB/day.
- **Yearly:** 15 PB * 365 ≈ **5 Exabytes/year**.
- *Cost Implication:* At $0.02/GB, 5 EB is $100M/month. Must optimize.

### Derived Data (Thumbnails)
- Each photo gets:
  - Small (10KB)
  - Medium (50KB)
  - Large (200KB)
- **Total Overhead:** ~250KB per photo.
- **Scale:** 5-10% of total storage is thumbnails.

## Bandwidth Estimation

### Ingress
- 15 PB / 86400s ≈ **1.4 Tbps** sustained average.
- Peak (New Year): 5-10 Tbps.

### Egress (CDN)
- Read ratio is lower than social media (Private gallery).
- Assume 20% of photos are viewed again.

## Metadata Scale

### Table Rows
- 2 Billion writes/day -> 700 Billion rows/year.
- **Schema:** `PhotoID, UserID, Timestamp, Lat, Long`.
- **Index:** `(UserID, Timestamp)` - Clustered Index for fast timeline Scroll.
- **DB Size:** 700B * 100 Bytes = **70 TB/year**.
- Need Horizontal Sharding by UserID.

## Compute

### Image Processing
- **Task:** Resize, Compress, AI analysis.
- **Cost:** CPU/GPU intensive.
- **Scale:** 30,000 requests/sec.
- **Lambda/Workers:** Need massive auto-scaling worker fleet.

## Output Checklist

✔ **Storage:** 5 Exabytes/year (Massive scale)  
✔ **Metdata:** 700 Billion rows/year (Sharded DB needed)  
✔ **Throughput:** 1.4 Tbps write load  
✔ **Compute:** Heavy Image Processing workload estimation
