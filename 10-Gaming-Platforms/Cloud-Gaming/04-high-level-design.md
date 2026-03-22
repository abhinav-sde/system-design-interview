# Step 4 → High Level Design (HLD)

## Goal
System architecture for Remote Rendering

## Architecture Diagram

```
       ┌───────────────┐
       │ User (Client) │
       │ (Decoder)     │
       └───────▲───────┘
               │ WebRTC (UDP)
      ┌────────▼─────────┐
      │ Edge Gateway     │
      │ (STUN/TURN)      │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐      ┌───────────────┐
      │ Game Instance    │◄─────┤ Input Stream  │
      │ (VM / Pod)       │      │ (Control)     │
      └────────┬─────────┘      └───────────────┘
               │ Video/Audio
      ┌────────▼─────────┐
      │ Hardware Encoder │ (NVENC)
      └────────┬─────────┘
               │ RTP Packets
      ┌────────▼─────────┐
      │ Streamer Svc     │
      │ (Rate Control)   │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐
      │ User (Client)    │
      └──────────────────┘
```

## Component Breakdown

### 1. Edge Initializer
- **Role:** Handshake.
- **Logic:** User connects to `play.stadia.com`. Returns IP of nearest Edge Node with available Slot.

### 2. Game VM (The Worker)
- **Stack:** Windows/Linux + DirectX/Vulkan + Game Binary.
- **Capture Hook:** Instead of sending frame to HDMI, it copies Framebuffer to Encoder.

### 3. Encoder (Hardware)
- **Role:** Compresses Raw Frames.
- **Input:** 4K Raw (12 Gbps).
- **Output:** HEVC Stream (35 Mbps).
- **Speed:** Must finish in < 8ms.

### 4. Streamer (WebRTC Sender)
- **Role:** Packetizing.
- **Logic:** Add Sequence Numbers. Encryption (SRTP). Forward Error Correction (FEC).

## Data Flows

### Flow: Game Loop
1. Game Engine renders frame `N` to GPU Memory.
2. Capture Driver copies frame to Generic Buffer.
3. Encoder reads Buffer, writes H.265 bitstream.
4. Streamer reads bitstream, splits into 1200-byte UDP packets.
5. Sends burst to Client.
6. Client receives, re-assembles, Decodes, Flips buffer to screen.

## Output Checklist

✔ **Architecture:** Capture -> Encode -> Packetize pipeline  
✔ **Hardware:** Importance of NVENC/Hardware hook  
✔ **Protocol:** WebRTC/RTP usage  
✔ **Edge:** Gateway selection logic
