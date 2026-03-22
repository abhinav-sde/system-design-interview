# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Live Streaming

## 1. Protocol: HLS vs WebRTC vs RTMP

### Option A: RTMP (Flash)
**Pros:** Instant (<1s).
**Cons:** Dead standard. Needs Flash player (dead). No CDN support.
**Usage:** Only for Ingest (OBS -> Server).

### Option B: WebRTC (Zoom style)
**Pros:** Real-time (<500ms).
**Cons:** UDP based (Artifacts). Hard to cache (P2P mesh limitations). Expensive (Server must send stream to every user, no CDN offload).
**Verdict:** Too expensive for 1M viewers.

### Option C: HLS / DASH (Chosen)
**Pros:** Uses HTTP. Runs on standard CDNs. Cheap.
**Cons:** High Latency (10s+).
*Fix:* LL-HLS brings this down to 3s, acceptable for "Live" broadcast.

## 2. Transcoding: Client vs Server

### Option A: Client Side (Streamer does it)
*Mechanism:* OBS sends 1080p stream AND 720p stream AND 480p stream.
**Pros:** Free compute for Platform.
**Cons:** Requires streamer to have NASA internet (Upload speed).

### Option B: Server Side (Chosen)
*Mechanism:* OBS sends 1080p high bitrate. Server downscales.
**Pros:** Streamer only needs good upload for one stream. Quality control.
**Cons:** Massive CPU cost (~$$,$$$).

## 3. Chat: Polling vs WebSocket

### Option A: Polling (AJAX)
*Mechanism:* `setInterval(() => getMessages(), 1000)`.
**Pros:** Simple HTTP.
**Cons:** Server death by 1M requests/sec. Latency.

### Option B: WebSocket (Chosen)
*Mechanism:* Persistent connection.
**Pros:** Low overhead. Instant.
**Cons:** Stateful servers. Handling 1M open TCP connections requires specialized gateways (C10M problem).

## 4. Storage: VOD Creation

### Option A: Post-Process
*Mechanism:* After stream ends, take raw chunks, re-encode to MP4.
**Pros:** Perfect file.
**Cons:** Available 1 hour after stream ends.

### Option B: Live-to-VOD (Chosen)
*Mechanism:* Playback playlist *becomes* the VOD playlist.
**Pros:** Instant VOD availability.
**Cons:** Any live glitches (buffering) are permanently in the VOD.

## Output Checklist

✔ **Protocol:** WebRTC vs HLS cost analysis  
✔ **Ingest:** Server-side transcoding justification  
✔ **Chat:** WebSocket vs Polling  
✔ **VOD:** Instant availability strategy
