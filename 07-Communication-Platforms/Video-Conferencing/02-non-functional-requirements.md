# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Zoom-like Service

## Performance Requirements

### Latency
- **Delay:** < 150ms preferred. Maximum 400ms.
- **Jitter:** < 30ms variance.
- **Join Time:** < 2s to enter room and see video.

### Quality
- **Resolution:** Up to 1080p for Screen Share. 720p for Faces.
- **Audio:** Opus codec (High fidelity). Audio priority > Video priority. (Never drop audio).

## Scalability

### Room Size
- **Standard:** 100 participants.
- **Large:** 1000 participants (Webinar mode).
- **Concurrency:** Handling millions of simultaneous streams globally.

## Availability

### Uptime
- **Target:** 99.99%.
- **Failover:** If a Media Server crashes, clients must auto-reconnect to another one instantly (~2s glitch).

## Reliability

### Network Resilience
- **Packet Loss:** Must handle up to 20% packet loss without audio breaking (FEC - Forward Error Correction).
- **Connectivity:** Must traverse Firewalls/NATs (STUN/TURN servers).

## Efficiency

### Bandwidth
- **Uplink:** ~1-2 Mbps per user sending video.
- **Downlink:** Intelligent selection. Don't download 49 x HD streams. Download 49 x Thumbnails.

### Compute
- **Client:** Minimize decoding load.
- **Server:** SFU is CPU light (Just forwarding), but Bandwidth heavy (PPS).

## Security

### Transport
- **Encryption:** DTLS-SRTP (Standard WebRTC encryption).
- **Meeting Security:** Waiting Rooms, Passcodes, Host Controls.

## Output Checklist

✔ **Latency:** Strict < 150-400ms budget  
✔ **Audio:** Priority of Audio over Video defined  
✔ **Resilience:** Handling packet loss (FEC) and NAT traversal (STUN/TURN)  
✔ **Efficiency:** Downlink optimization (Simulcast/Thumbnails)
