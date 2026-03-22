# Step 3 → Estimate Scale

## Goal
Estimate capacity for a TikTok-scale system

## User Traffic

### Active Users
- **DAU:** 200 Million
- **Avg Time:** 60 mins/day (High engagement)
- **Avg Videos:** 100 videos/day per user

### Requests Per Second (RPS)
- **Video Views:** 200M * 100 = 20 Billion views/day
- **RPS:** 20B / 86400 ≈ **230,000 views/sec**
- **Peak RPS:** ~460,000 views/sec

- **Uploads:** 2% users upload daily = 4 Million uploads/day
- **Upload RPS:** 4M / 86400 ≈ **46 uploads/sec**

## Bandwidth Scale (Extreme)

### Egress (Streaming)
- Avg video size (compressed): 4 MB
- 20B views * 4 MB = **80 PB (Petabytes)/day**
- **Throughput:** 80 PB / 86400 ≈ **925 GB/sec** (approx 1 Tbps!)
- **Constraint:** This is Internet-backbone scale. Requires global Multi-CDN distribution.

### Ingress (Uploads)
- Avg upload size (raw): 50 MB
- 4M uploads * 50 MB = **200 TB/day**
- **Throughput:** 2.3 GB/sec (Manageable compared to egress)

## Storage Estimation

### Media Storage
- 200 TB raw + (Transcoded Versions)
- Transcoding (360p, 720p, 1080p, different codecs) ≈ 2x raw size
- Total New Storage: 200 TB (raw) + 400 TB (processed) = **600 TB/day**
- **Annual Storage:** 600 TB * 365 ≈ **219 PB/year**

### Metadata & Analytics
- Vector Embeddings for AI: High dimensional data for every video.
- 1KB per video metadata * 4M = 4 GB/day (Negligible storage, but high IOPS for search).

## Processing Power (Compute)

### Transcoding
- 4M videos/day.
- Avg encoding time: 1 min per video on 1 Core.
- Compute needed: 4M minutes / 1440 mins-per-day ≈ **2,700 CPU Cores** running 24/7.
- Buffer for Peak: 5,000+ Cores.

## Summary Table

| Metric | Value | Constraint |
|--------|-------|------------|
| **Streaming Egress** | 80 PB/day | **Extreme** |
| **New Storage** | 600 TB/day | **Very High** |
| **View RPS** | 230K/sec | High |
| **Upload Compute** | 5K Cores | Costly |

*Note: Infrastructure cost for this system is dominated by Bandwidth (CDN) and Storage.*

## Output Checklist

✔ **Egress:** Identified as the primary bottleneck (1 Tbps)  
✔ **Storage:** 200PB+/year scale confirmed  
✔ **Compute:** Transcoding core estimation  
✔ **Ratio:** Read(View)-to-Write(Upload) asymmetry highlights CDN importance
