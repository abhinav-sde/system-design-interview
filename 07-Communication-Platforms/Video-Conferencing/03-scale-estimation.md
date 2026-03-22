# Step 3 → Estimate Scale

## Goal
Estimate capacity for global Zoom infrastructure

## Traffic Estimation

### Volume
- **Concurrent Meetings:** 1 Million.
- **Avg Participants:** 5.
- **Total Users:** 5 Million concurrent active streams.

### Bandwidth (The Limit)
- **Ingress (Upload):** 5M users * 1.5 Mbps = **7.5 Tbps**.
- **Egress (Download):** In an SFU, Egress > Ingress.
  - If 5 users talk, each receives 4 streams.
  - Rate: 5M users * (1.5 Mbps * 4 streams? No, probably 1 HiReq + 4 LoRes).
  - Roughly 10-20 Tbps global Egress.
- *Insight:* This is primarily a Bandwidth problem, not a Storage problem.

## Compute (Media Servers)

### SFU Capacity
- A customized Nginx/Linux server can handle ~5 Gbps or ~500 concurrent streams.
- **Servers Needed:** 5M streams / 500 = **10,000 Media Servers**.
- **Distribution:** Must be geo-distributed (Pop) to be close to users. 50+ Data Centers.

## Storage (Recording)

### Cloud Recording
- 10% of meetings recorded.
- 100k recorded meetings/hour.
- **Bitrate:** Transcoded to MP4 (1GB / hour).
- **Storage Rate:** 100 TB/hour.
- **Daily:** 2.4 PB/day. (Similar to YouTube/Netflix ingest scale).

## Output Checklist

✔ **Bandwidth:** 20 Tbps Egress load (Massive networking cost)  
✔ **Fleet:** 10,000+ Edge Media Servers required  
✔ **Geo:** Requirement for Edge PoPs  
✔ **Storage:** 2.4 PB/day recording storage
