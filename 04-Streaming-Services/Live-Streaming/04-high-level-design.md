# Step 4 → High Level Design (HLD)

## Goal
System architecture for Live Streaming Platform

## Architecture Diagram

```
[Broadcaster] ───(RTMP)──► [Ingest PoP] ──► [Transcoder Cluster]
                                                  │
                                                  ▼
                                            [Origin Store] (HLS Cache)
                                                  │
       ┌──────────────────────────────────────────┴────────────────────────┐
       │                                                                   │
       ▼                                                                   ▼
 [CDN Edge] ◄──(Request manifest.m3u8)── [Viewer A]                   [S3 Archiver]
                                                                        (VOD/DVR)
       
 ---------------------- CHAT SYSTEM -------------------------
 
 [Viewer A] ◄──(WebSocket)──► [Chat Gateway] ──► [PubSub (Redis)]
```

## Component Breakdown

### 1. Ingest Server (Point of Presence)
- **Protocol:** RTMP / SRT.
- **Function:** Authenticate Stream Key. Terminate connection close to user. Use Backbone to send to central Transcoder.

### 2. Transcoding Service
- **Input:** Raw RTMP Stream.
- **Process:** Decode -> Resize (1080p, 720p...) -> Encode (H.264) -> Segment (.ts 2s chunks).
- **Output:** Writes HLS segments to Origin (Redis/Memcached).

### 3. Distribution (CDN)
- **Origin Shield:** Protects Transcoder from 1M requests.
- **Edge:** Caches `.ts` files. Uses **Chunked Transfer Encoding** for low latency.

### 4. Chat System
- **Gateway:** WebSocket server maintaining persistent connections.
- **PubSub:** Redis Cluster. Routes messages from Sender -> Channel -> Receivers.
- **Buffer:** Ring buffer to store last 50 messages for new joiners.

## Data Flows

### Flow: Stream Propagation
1. Gamer sends RTMP to `ingest-us-west.twitch.tv`.
2. Ingest forwards to `Transcoder-01`.
3. `Transcoder-01` creates `segment_50.ts` and updates `index.m3u8`.
4. Pushes to Origin Cache.
5. Viewer polls CDN `get /index.m3u8`.
6. CDN fetches from Origin (if stale) -> Returns new list.
7. Viewer requests `segment_50.ts`.
8. **Latency:** Segment Duration (2s) + Ingest (1s) + CDM (1s) ≈ 4-5s.

### Flow: Chat Message
1. User types "PogChamp".
2. WEbsocket sends to Gateway.
3. Gateway publishes to `Redis Channel: #ninja`.
4. 100 Gateways subscribed to `#ninja` receive message.
5. Gateways push to 100,000 connected clients.
6. *Optimization:* If message rate > 50/sec, Gateways drop messages for non-subs (Sampled/Lossy Chat).

## High Availability
- **Ingest Failover:** If Transcoder A dies, Ingest reroutes RTMP to Transcoder B. Disruption < 2s.
- **CDN Redundancy:** Multiple CDN vendors.

## Output Checklist

✔ **Architecture:** Ingest -> Transcode -> CDN pipeline  
✔ **Latency:** Explained propagation delay source  
✔ **Chat:** PubSub architecture defined  
✔ **Reliability:** Failover strategies
