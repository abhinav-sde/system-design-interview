# Step 3 → Estimate Scale

## Goal
Estimate capacity for global streaming giant (200M Users)

## Storage Estimation (The Content Library)

### Source Content
- **Library Size:** 20,000 Movies/Episodes.
- **Master File:** 50GB avg (ProRes).
- **Raw Storage:** 20,000 * 50GB = **1 PB (Petabyte)**.

### Transcoded Assets (Explosion)
- For every movie, we generate:
  - **Resolutions:** 4K, 1080p, 720p, 480p, 360p.
  - **Codecs:** H.264 (Old devices), H.265 (New), VP9, AV1.
  - **Profiles:** High, Main, Baseline.
  = ~20 Video Files.
- **Size Multiplier:** Compressed versions total ~20GB.
- **Total Storage:** 20,000 * 20GB = **400 TB** (Surprisingly small compared to UGC platform like YouTube).

## Bandwidth Estimation (The Real Cost)

### Streaming Traffic
- **DAU:** 100 Million.
- **Avg Watch Time:** 2 hours/day.
- **Avg Bitrate:** 3 Mbps (Mix of SD/HD/4K).
- **Data per User:** 3 Mbps * 7200s = 21,600 Mb = **2.7 GB/day**.
- **Total Egress:** 100M * 2.7 GB = **270 PB/day**.
- **Throughput:** 270 PB / 86400 ≈ **3.1 Terabits/sec (Tbps)**.
- **Peak (Prime Time):** ~10 Tbps.
- **Constraint:** This requires a dedicated CDN (Open Connect) or massive ISP parternships.

## Compute Infrastructure

### Transcoding Farm
- **New Content:** 10 titles/day.
- **Reprocessing:** Re-encoding entire library to AV1 (months-long job).
- **Pre-Computation:** Unlike YouTube, we can take 24 hours to encode a movie perfectly.
- **Spot Instances:** Use cheap pre-emptible instances for encoding jobs.

### Control Plane
- **API Requests:** "Get Manifest" - Lightweight.
- **Heartbeats:** "Still watching at 10:05" - Every 10s.
- **QPS:** 40M concurrent * 0.1 QPS = **4 Million QPS** (Heartbeats).

## Output Checklist

✔ **Bandwidth:** 10 Tbps peak identified (Critical bottleneck)  
✔ **Storage:** Relatively small (PB range) compared to YouTube  
✔ **Compute:** Offline-heavy (High quality encoding)  
✔ **QPS:** Heartbeat traffic vs Playback traffic
