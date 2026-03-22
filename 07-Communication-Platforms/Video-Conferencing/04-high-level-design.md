# Step 4 → High Level Design (HLD)

## Goal
System architecture for Video Conferencing

## Architecture Diagram

```
       ┌───────────────┐        ┌───────────────┐
       │ User A (Host) │        │ User B (Guest)│
       └───────▲───────┘        └───────▲───────┘
               │ WebRTC                 │ WebRTC (UDP)
      ┌────────▼────────────────────────▼────────┐
      │          Edge Media Server (SFU)         │
      │       (Selective Forwarding Unit)        │
      └─────────────────────┬────────────────────┘
                            │
                  ┌─────────▼─────────┐
                  │ Orchestrator /    │ ◄─── Manages Room State 
                  │ Signaling Server  │      "Who is in Room X?"
                  └─────┬────────┬────┘
                        │        │
           ┌────────────▼──┐  ┌──▼────────────┐
           │ Redis         │  │ Recording Svc │
           │ (Room Mapping)│  │ (Composer)    │
           └───────────────┘  └──────┬────────┘
                                     │
                             ┌───────▼────────┐
                             │ S3 Bucket      │
                             │ (MP4 Files)    │
                             └────────────────┘
```

## Component Breakdown

### 1. Signaling Server (WebSocket)
- **Role:** The "Control Plane".
- **Function:**
  - Clients connect here first (HTTP/WS).
  - Exchanges **SDP** (Session Description Protocol) logic: "I support Codec H.264, IP 1.2.3.4".
  - Assigns client to best available SFU.

### 2. Selective Forwarding Unit (SFU) - The Data Plane
- **Role:** Packet Router.
- **Logic:**
  - Receives A's video.
  - Checks subscriptions (Who needs A?).
  - Forwards A's packets to B, C, D.
  - **Does NOT Transcode** (Too expensive). Just forwards.

### 3. Orchestrator / Global Load Balancer
- **Role:** Intelligent Routing.
- **Logic:**
  - Room 123 has User A in London and User B in New York.
  - Option 1: Pick SFU in Atlantic (Bad).
  - Option 2: Pick SFU in London for A, SFU in NY for B, and **Cascade** between them.

### 4. Recording Service
- **Role:** Since SFU doesn't merge video, this is a "Ghost User".
- **Logic:** Connects to room, subscribes to ALL streams, decodes them, composites them into a grid (ffmpeg), saves MP4.

## Data Flows

### Flow: Meeting Setup
1. User A `POST /create_room`. API returns `RoomID: 123`.
2. User A Connects WS to Signaling Svc. `Join(123)`.
3. Signaling Svc allocates `SFU-Node-99`.
4. User A performs ICE Handshake (STUN/TURN) with `SFU-Node-99`.
5. Tunnel open.

### Flow: A/V Routing (Simulcast)
1. User A uploads 3 streams: High(1080p), Med(720p), Low(180p).
2. SFU receives all 3.
3. User B (Active Speaker View) requests High. SFU forwards High.
4. User C (Grid View of 49 ppl) requests Low. SFU forwards Low.

## Output Checklist

✔ **Architecture:** Control Plane (Signaling) vs Data Plane (SFU) separation  
✔ **Simulcast:** Mechanism for quality adaptation explained  
✔ **Recording:** "Ghost User" pattern for cloud recording  
✔ **Cascading:** Mention of Multi-region SFU cascading
