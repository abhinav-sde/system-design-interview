# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Video Conferencing App (like Zoom, Google Meet, Microsoft Teams)

## Core Use Cases

### User Facing
- **Call Setup:** Instant meeting or Scheduled link.
- **A/V Streaming:** 1-to-1 or 1-to-N (Group Call).
- **Screen Sharing:** Broadcast desktop stream.
- **Chat:** Text chate alongside video.
- **Recording:** Save meeting for later.

### System Facing
- **Quality Adaptation:** Downgrade to 360p if user bandwidth drops.
- **Global Reach:** Low latency across continents.

## Core Features (MVP)

✅ Signaling Server (Room Setup)  
✅ Media Server (SFU architecture)  
✅ WebRTC Protocol Support  
✅ Adaptive Bitrate (Simulcast)  
✅ Participant Management (Mute/Kick)  

## Optional Features (Nice-to-Have)

⭐ Virtual Backgrounds (Client-side ML)  
⭐ Breakout Rooms  
⭐ Live Transcriptions  
⭐ Dial-in (PSTN bridge)  

## Scope Boundaries

### In Scope
- Real-time video/audio routing.
- Group calls up to 1000 participants.
- Cloud recording.

### Out of Scope
- Scheduling Calendar (we assume a simple "Create Room" API).
- Complex E2EE key management for Enterprise (focus on transport security).

## Example Clarification Questions

**Q1:** Latency budget?  
**A:** Real-time. < 400ms Glass-to-Glass. Above this, people talk over each other.

**Q2:** Protocol?  
**A:** UDP is mandatory. TCP retransmission delay is unacceptable for live conversations.

**Q3:** Architecture - Mesh, SFU or MCU?  
**A:** **SFU (Selective Forwarding Unit)**. Mesh doesn't scale > 4 users. MCU is too expensive (Transcoding). SFU is the industry standard (Zoom/Meet).

**Q4:** Scale?  
**A:** 10M Concurrent Meetings. 100M Daily Participants.

## User Workflows

### Workflow 1: Joining a Call
```
User clicks link `meet.google.com/abc-xyz`.
Client connects to "Signaling Server" (WebSocket).
"I am User A, joining Room ABC".
Signaling Server replies: "Connect to Media Server IP: 1.2.3.4".
Client initiates WebRTC handshake (SDP Exchange) with Media Server.
Connection established.
```

### Workflow 2: Speaking
```
User A talks.
Client sends UDP packets (RTP) to Media Server.
Media Server forwards RTP packets to Users B, C, D.
```

## Key Challenges specific to Video Conference
1.  **Jitter/Packet Loss:** UDP is unreliable. Needs logic to hide glitches (PLC - Packet Loss Concealment).
2.  **Bandwidth Heterogeneity:** User A has 100Mbps, User B has 3G. User A shouldn't look blurry to B just because C has bad internet. (Solved by Simulcast).
3.  **CPU Usage:** Decoding 49 video streams melts laptops.

## Output Checklist

✔ **Architecture:** SFU (Selective Forwarding Unit) chosen  
✔ **Protocol:** UDP/WebRTC mandatory  
✔ **Challenges:** Latency and Heterogeneous bandwidth handling  
✔ **Feature:** Recording pipeline identified
