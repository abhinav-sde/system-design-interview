# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Live Streaming Platform (like Twitch, YouTube Live)

## Core Use Cases

### Streamer (Broadcaster)
- **Ingest:** Stream gameplay/video via OBS (RTMP/SRT).
- **Dashboard:** See real-time viewer count, health status.
- **Interaction:** Engage with chat.

### Viewer
- **Watch:** Low latency video (< 5s lag desirable).
- **Chat:** Real-time messaging with streamer/community.
- **Engage:** Emotes, Donations, Polls.

Core Features (MVP)
✅ RTMP Ingestion Server  
✅ Live Transcoding (720p/1080p)  
✅ HLS/Dash Distribution  
✅ Real-time Chat (IRC/WebSocket)  
✅ DVR (Rewind live stream)  

## Optional Features (Nice-to-Have)

⭐ Ultra-Low Latency (WebRTC < 1s)  
⭐ Clips (User generated highlights)  
⭐ Raids (Send viewers to another channel)  
⭐ Channel Points/Currency  
⭐ Content moderation (AI)  

## Scope Boundaries

### In Scope
- One-to-Many broadcasting (1 Streamer -> 100k Viewers).
- Transcoding live feeds.
- Live Chat scaling.

### Out of Scope
- Many-to-Many (Video Conferencing/Zoom) - Different architecture (SFU/MCU).
- VOD Storage (Long term archiving is secondary).

## Example Clarification Questions

**Q1:** Latency sensitivity?  
**A:** Critical. 30s delay makes Chat interaction impossible. Target < 5s.

**Q2:** Scale?  
**A:** 2M Concurrent Viewers on a single stream (e.g., World Cup Final).

**Q3:** Protocol?  
**A:** RTMP for input (Industry standard for OBS). HLS/DASH for output (Standard for Players).

**Q4:** Recording?  
**A:** Yes, convert Live to VOD immediately after stream ends.

## User Workflows

### Workflow 1: Start Streaming
```
Streamer hits "Start Streaming" in OBS.
OBS pushes RTMP stream to `ingest.twitch.tv`.
Ingest Server authenticates key.
Forwards to Transcoder -> CDN.
Channel goes "Live" in UI.
```

### Workflow 2: Watching
```
User visits Channel Page.
Player polls `manifest.m3u8` every 2 seconds.
Downloads latest `.ts` segments.
Chat connects via WebSocket.
```

## Key Challenges specific to Live
1.  **Thundering Herd:** 1 Million users requesting segment `chunk_100.ts` at the exact same second.
2.  **Latency vs Stability:** Lower latency = Higher buffering risk.
3.  **Chat Scale:** Chat moves so fast it's unreadable (Matrix scrolling).

## Output Checklist

✔ **Type:** Live Broadcasting (1-to-Many)  
✔ **Latency:** Critical for interaction (<5s)  
✔ **Protocol:** RTMP Ingest -> HLS Egress  
✔ **Scale:** Single stream concurrency (Thundering Herd)
