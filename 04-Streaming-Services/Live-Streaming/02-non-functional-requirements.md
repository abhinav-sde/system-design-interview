# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Live Platform

## Performance Requirements

### Latency (Glass-to-Glass)
- **Standard Latency:** 10-15s (HLS Standard).
- **Low Latency:** 2-5s (LL-HLS / CMAF).
- **Real-Time:** < 1s (WebRTC) - Costly, trade-off quality.
- **Target:** ~5 seconds (Good balance for Chat).

### Throughput
- **Ingest:** High bitrate (6-10 Mbps upload from streamer).
- **Egress:** Massive. 1M Viewers * 5 Mbps = 5 Tbps for ONE channel.

## Scalability

### Viewer Concurrency
- Handle **2 Million** concurrent viewers on single channel.
- Handle **10 Million** total platform concurrents.
- **Chat:** Handle 100k messages/sec on one channel.

### Ingest Scaling
- Support 100k active live streams simultaneously.

## Availability

### Uptime
- **Target:** 99.99%.
- **Stream Resilience:** If a transcoder crashes, stream must recover < 5s. (Seamless failover).

## Reliability

### Jitter/Packet Loss
- UDP/SRT usage for ingest to tolerate packet loss.
- TCP for playback to ensure quality (Buffering preferred over artifacts).

## Consistency

### Chat Ordering
- Absolute ordering required. Message B cannot appear before Message A.
- **View Count:** Eventually consistent (Update every 10s).

## Efficiency

### Cost
- Live transcoding is CPU intensive (No "Do it later" option).
- **Strategy:** Only transcode (source -> 1080p, 720p, 480p) for Partnered streamers. Everyone else gets Passthrough (Source only).

## Security

### Stream Key
- Must be kept secret. If leaked, anyone can hijack stream.
- **RTMPS:** Encrypted ingest.

### Copyright
- Real-time Audio fingerprinting to mute copyrighted music live.

## Output Checklist

✔ **Latency:** Defined Glass-to-Glass target (~5s)  
✔ **Scale:** 2M concurrent viewers scenario  
✔ **Resilience:** Stream recovery reqs  
✔ **Cost:** Tiered transcoding (Partners vs Everyone) strategy
