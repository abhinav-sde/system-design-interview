# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Video Conferencing

## 1. Network Topology: P2P Mesg vs MCU vs SFU

### Option A: Mesh (P2P)
Every client sends to every other client.
**Pros:** Free (no server bandwidth). E2EE easy.
**Cons:** Bandwidth = N*N. Melts client. Capable of max 3-4 users.
**Verdict:** Good for 1:1 calls (WhatsApp). Bad for Zoom.

### Option B: MCU (Multipoint Control Unit)
Server decodes all streams, mixes them into one "Composite" video, encodes, sends to client.
**Pros:** Client is happy (Receive only 1 stream).
**Cons:** **Extremely Expensive**. Decoding/Encoding 100 streams costs $$$. High latency.
**Verdict:** Used in old Polycom systems. Rare now.

### Option C: SFU (Selective Forwarding Unit) - (Chosen)
Server routes packets. No transcoding.
**Pros:** Cheap CPU. Low latency.
**Cons:** High Bandwidth (Client receives multiple streams).
**Verdict:** Industry Standard for Zoom/Meet/Teams.

## 2. Protocol: TCP vs UDP

### Option A: TCP / HTTP / RTMP
**Pros:** Reliable. Ordered.
**Cons:** Head-of-line blocking. If Packet 1 is lost, Packet 2,3,4 wait. Causes buffering/lag.
**Verdict:** Unusable for real-time interaction.

### Option B: UDP / WebRTC (SRTP) - (Chosen)
**Pros:** Fast. Fire and forget.
**Cons:** Packet loss. Unordered.
**Verdict:** Mandatory. The application layer handles reliability (FEC) only where needed.

## 3. Video Coding: AVC (H.264) vs VP9/AV1

### Option A: H.264
**Pros:** Hardware support on every toaster (100% devices).
**Cons:** Larger file size. Licensing costs (sometimes).

### Option B: VP9/AV1
**Pros:** Better compression (save 30% bandwidth).
**Cons:** CPU heavy decode on old phones.
**Verdict:** Use H.264 as baseline, negotiate VP9 if both clients support it.

## 4. Encryption: E2EE in SFU

### Problem
If SFU just routes packets, it can't read them?
Actually, WebRTC is Hop-by-Hop encryption (DTLS). Client -> SFU (Decrypt) -> SFU (Encrypt) -> Client.
**True E2EE:** Insertable Streams. Client encrypts payload with Key X. SFU sees UDP headers but opaque payload.
**Tradeoff:** Harder to debug network issues.

## Output Checklist

✔ **Topology:** Mesh vs MCU vs SFU detailed comparison  
✔ **Protocol:** Why TCP fails for video  
✔ **Codecs:** H.264 vs Modern Codecs tradeoff  
✔ **Security:** Hop-by-Hop vs Insertable Streams E2EE
