# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Video Pipeline and Congestion Control

## 1. Zero-Copy Pipeline

**Problem:** Copying a 4K Frame from GPU -> CPU -> RAM -> Network is too slow.
**Solution:** DMA (Direct Memory Access).
- **Technique:** NVIDIA GPUDirect / Framebuffer Capture.
- Game Render -> VRAM.
- Encoder -> Reads *same* VRAM.
- CPU only touches the compressed 35 Mbps output, not the 12 Gbps raw frame.

## 2. Adaptive Bitrate (AIMD)

**Problem:** Network fluctuates. 35 Mbps -> 10 Mbps.
- **TCP Approach:** Pause and Buffer. (Unacceptable).
- **Gaming Approach:** Reduce Quality.

**Algorithm (Google Congestion Control - GCC):**
1. **Receiver:** Measures packet arrival time.
2. **Feedback:** Sends RTCP `REMB` (Receiver Estimated Maximum Bitrate) to Sender.
3. **Sender:**
   - If `PacketLoss > 2%` OR `Delay Increasing`:
     - **Drop Resolution:** 4K -> 1080p.
     - **Drop Bitrate:** Increase compression (Blockier).
     - **Drop FPS:** 60 -> 30 (Last resort).
   - If network stable: Probe for higher bandwidth.

## 3. Input Handling (The "Negative Latency" Trick)

**Problem:** 50ms lag feels "floaty".
**Mitigation:** Can't do Client Prediction (Game logic is on server).
**Tricks:**
- **Local Cursor:** Draw mouse cursor locally (don't wait for video stream cursor).
- **High FPS Capture:** Capture at 120fps, send at 60fps. Reduces "scanout" latency.

## 4. QoS (Quality of Service)

- **DSCP Tags:** Tag UDP packets as "Real-time" so Routers prioritize them over Netflix downloads.
- **FEC (Forward Error Correction):** Send 5% extra redundant packets. If 1 drops, reconstruct it without asking for retransmit.

## Output Checklist

✔ **Optimization:** Zero-copy GPU path explanation  
✔ **Adaptive:** Congestion control logic (Resolution/Bitrate scaling)  
✔ **Latency:** Negative Latency tricks (Local cursor)  
✔ **Network:** FEC and QoS tagging
