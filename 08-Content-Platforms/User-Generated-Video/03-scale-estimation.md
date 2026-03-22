# Step 3 → Estimate Scale

## Goal
Estimate capacity for YouTube (The biggest scaler)

## Storage Estimation

### Upload Volume
- **Statistic:** 500 hours uploaded / minute.
- **Master Bitrate:** 50 Mbps (4K Raw-ish).
- **Size Per Min:** 500 hrs * 60 mins * 50 Mbps 
  - = 30,000 mins * 375 MB/min
  - = 11,250,000 MB / min 
  - ≈ **11 TB / minute** (Originals).
- **Daily Ingest:** 11 TB * 1440 ≈ **16 PB / day**.
- **Yearly:** ~6 Exabytes (Just for originals).
- **Transcoded Versions:** Add 50% overhead. 
- **Total:** ~9 Exabytes/year.
- *Conclusion:* We need custom hardware or massive S3 contracts.

## Throughput Estimation

### Egress (CDN)
- **Active Users:** 100 Million concurrent.
- **Avg Bitrate:** 2 Mbps (HD Mobile).
- **Total:** 100M * 2 Mbps = **200 Tbps**.
- *Comparison:* Total Internet Traffic is ~1000 Tbps. YouTube is a significant chunk.

### Ingress (Upload)
- 11 TB/min ≈ **1.5 Tbps** consistent upload stream.

## Cache Efficiency

### The Long Tail
- **Pareto Principle:** 20% of videos get 80% views? 
- For YouTube, it's more extreme: 1% get 90% views.
- **Cache Hit Ratio:** 95% served from CDN Edge.
- **Backend Fetch:** Only 5% hits Origin Storage.

## Output Checklist

✔ **Ingest:** 16 PB/day (Extreme storage challenge)  
✔ **Egress:** 200 Tbps (Requires global CDN build-out)  
✔ **Cache:** The "Long Tail" implication for storage vs CDN  
✔ **Scale:** Exabyte-scale infrastructure
