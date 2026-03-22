# Step 3 → Estimate Scale

## Goal
Estimate capacity for Twitch-like global platform

## Bandwidth Estimation (Egress is King)

### The "Big Event" Scenario
- **Viewers:** 2 Million.
- **Bitrate:** 4 Mbps average.
- **Total Throughput:** 2M * 4 Mbps = **8 Tbps** (For ONE stream).
- **Platform Total:** ~50 Tbps peak.
- *Analysis:* Requires massive CDN offloading (99% traffic served by edge).

## Bandwidth Estimation (Ingest)

### Active Streamers
- **Concurrent Streamers:** 100,000.
- **Upload Bitrate:** 6 Mbps.
- **Ingest Traffic:** 100k * 6 Mbps = **600 Gbps**.
- *Analysis:* High, but manageable by regional PoPs (Point of Presence).

## Compute Estimation (Transcoding)

### Live Transcoding
- **Ratio:** 1 CPU Core per 1080p Stream (approx).
- **Partners:** 10,000 Partners get full transcoding (1080p/720p/480p/360p).
  - 10k * 4 versions = 40k internal streams.
  - Requires ~20,000 CPU Cores (GPU accel helps).
- **Affiliates/Public:** Passthrough only (No CPU encoding cost).

## Storage Estimation (DVR)

### Recording
- Everything is recorded to S3.
- **Streamers:** 100k.
- **Data Rate:** 6 Mbps = 0.75 MB/s.
- **Total Write Rate:** 100k * 0.75 MB/s = **75 GB/sec**.
- **Daily Storage:** 75 GB/s * 86400 ≈ **6.5 PB/day**.
- *Optimization:* Delete non-partner VODs after 14 days.

## Chat Scale

### The "Spam" Problem
- 2M viewers. 1% typing per second.
- **Throughput:** 20,000 Msgs/sec per channel.
- **Fan-out:** 20,000 Msgs * 2M Viewers = **40 Billion Dispatches/sec**.
- *Impossible limit:* We cannot send 40B WebSocket frames.
- *Solution:* Down-sampling / Slow mode / Aggregation.

## Output Checklist

✔ **Bandwidth:** 8 Tbps for single event scale  
✔ **Compute:** Transcoding core estimation  
✔ **Storage:** 6.5 PB/day buffering to VOD  
✔ **Chat:** 40B fan-out problem identified
