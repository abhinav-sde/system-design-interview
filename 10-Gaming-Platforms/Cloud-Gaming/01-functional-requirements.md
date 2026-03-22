# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Cloud Gaming Platform (like Google Stadia, NVIDIA GeForce Now, Xbox Cloud)

## Core Use Cases

### User Facing
- **Play:** Stream AAA game (Cyberpunk 2077) on weak hardware (Phone/Chromebook).
- **Input:** Controller/Keyboard inputs sent to server.
- **Output:** 4K/60fps video stream received.

### System Facing
- **Provisioning:** Allocate GPU instance.
- **Streaming:** Real-time low-latency video encoding (H.264/H.265/AV1).
- **Session:** Save states, profiles.

## Core Features (MVP)

✅ Remote Rendering (GPU Cluster)  
✅ Low Latency Video Stream (WebRTC)  
✅ Input Forwarding  
✅ Adaptive Bitrate (Prevent lag)  

## Optional Features (Nice-to-Have)

⭐ Multi-view (Squad stream)  
⭐ State Share (Share link to jump into game state)  
⭐ YouTube Integration (Click to Play)  

## Scope Boundaries

### In Scope
- The "Netflix for Games" infrastructure.
- The Streaming Engine.

### Out of Scope
- Game Store logic (Buying games).
- The Game logic itself (We treat the game as a black box producing frames).

## Example Clarification Questions

**Q1:** Latency Budget?  
**A:** Extremely tight. < 100ms *Click-to-Photon* latency. (Includes Network RTT + Encode + Decode + Display).

**Q2:** Video Quality?  
**A:** Up to 4K 60fps. HDR.

**Q3:** Protocols?  
**A:** WebRTC (UDP). TCP buffering is unacceptable.

**Q4:** Hardware?  
**A:** Custom Data Centers with Server-grade GPUs (Tesla/Quadro).

## User Workflows

### Workflow 1: Start Game
```
User clicks "Play".
Edge Orchestrator finds nearest Data Center (< 10ms ping).
Allocates GPU Slot.
Launches Game.
stablishes WebRTC Peer Connection.
```

### Workflow 2: Game Loop
```
User presses 'Space' (Jump).
Input sent via UDP to Server.
Game processes Jump. Renders Frame.
Encoder (Hardware) compresses Frame.
Stream sent via UDP to User.
Decoder (Client Phone) shows Jump.
```

## Key Challenges specific to Cloud Gaming
1.  **Latency:** The "Speed of Light" problem. You MUST be physically close to the user.
2.  **Bandwidth:** 4K stream consumes 35 Mbps constant.
3.  **Jitter:** Packet loss results in visual artifacts (Macroblocking), which is better than pausing.

## Output Checklist

✔ **Latency:** Click-to-Photon constraint  
✔ **Infrastructure:** GPU Edge presence requirement  
✔ **Protocol:** WebRTC/UDP necessity  
✔ **Bandwidth:** High consumption profile
