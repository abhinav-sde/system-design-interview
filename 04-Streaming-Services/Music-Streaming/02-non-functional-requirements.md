# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Spotify-like Service

## Performance Requirements

### Latency
- **Playback Start:** < 500ms (Faster than video).
- **Search:** < 200ms.
- **Skip Track:** < 200ms (Must feel instant).

### Throughput
- **High Concurrency:** Music is played in background for hours (Long sessions).
- **Egress:** Lower than Video, but higher concurrent connections.

## Scalability

### Library
- **100 Million Tracks.**
- **Metadata:** Rich graph (Artist -> Album -> Track -> Composer -> Producer).

### User Base
- **500M MAU.**
- **Playlists:** 4 Billion playlists (Users create many small lists).

## Availability

### Uptime
- **Target:** 99.9% (Audio is less "critical" than communication, but interruptions are annoying).
- **Offline Mode:** App must function fully without internet (Playback of downloaded content).

## Reliability

### Audio Fidelity
- No skipped beats or stuttering.
- **Adaptive Quality:** Seamless switch 320kbps -> 96kbps if network drops.

## Consistency

### Playlist Sync
- Eventual consistency.
- If I add a song on Mobile, it should appear on Desktop < 5s.

### Royalty & Stats
- Strong consistency for "Stream Count" aggregation (Money depends on it).

## Efficiency (Client Side)

### Battery / Storage
- **Power:** Audio decoding is cheap, but radio/network is expensive.
- **Strategy:** Download bursts (Grab 3 songs in 10s) -> Sleep Radio. Saves battery.
- **Cache:** Limit cache size (e.g., max 2GB) to respect user storage.

## Security

### DRM
- Audio must be encrypted.
- Keys rotated periodically.
- Prevent ripping (Output protection).

## Output Checklist

✔ **Latency:** "Instant skip" requirement  
✔ **Client Efficiency:** Burst download for battery saving  
✔ **Consistency:** Strong reqs for Royalty data  
✔ **Resilience:** Robust Offline mode
