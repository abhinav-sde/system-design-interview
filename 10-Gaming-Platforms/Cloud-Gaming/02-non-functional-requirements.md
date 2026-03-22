# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Stadia-like System

## Performance Requirements

### Latency Budget (Total 100ms)
- **Input:** 5ms.
- **Network RTT:** 20-30ms (Requires Edge DC).
- **Game Engine:** 16ms (60fps).
- **Encode:** 5-10ms (Hardware limit).
- **Decode:** 5-10ms (Client hardware).
- **Display:** 10ms (TV lag).
- *Margin:* Very thin.

### Throughput
- **Single Stream:** 25-50 Mbps.
- **Data Cap:** Users burn 10GB-20GB per hour.

## Scalability

### Edge Computing
- **Centralized:** AWS us-east-1 is too far for a user in Florida.
- **Distributed:** Need Nodes in every major metro (ISP peering points).

## Availability

### Uptime
- **Capacity Planning:** Unlike Netflix (Static files), we need available GPUs. "Out of Capacity" queues are real risks (See GeForce Now launch).

## Reliability

### Stream Stability
- **Packet Loss:** 1% loss ok. Artifacts appear.
- **Logic:** Game must not crash. User session persistence.

## Efficiency

### Encoding
- **Codec:** AV1 / H.265 (HEVC). Better compression = Lower bandwidth cost.
- **Hardware:** NVENC (NVIDIA Encoder) is mandatory. CPU encoding is too slow.

## Quality

### Visuals
- **Artifacts:** Minimize "macroblocking" in fast motion (e.g., foliage/confetti is hard to compress).
- **Resolution resolution:** Dynamic resolution scaling if bandwidth drops.

## Output Checklist

✔ **Latency:** Breakdown of the 100ms budget  
✔ **Edge:** Distributed nodes necessity  
✔ **Codec:** H.265/AV1 for bandwidth efficiency  
✔ **Capacity:** GPU availability challenges
