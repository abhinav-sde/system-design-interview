# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for YouTube-like Service

## Performance Requirements

### Latency
- **Playback Start (TTFB):** < 2s.
- **Buffering:** < 1% re-buffer rate.
- **Upload Processing:** 
  - Short video (< 5m): Ready in 30s.
  - Long video (1h): Ready in 10-20m.

### Throughput
- **Ingress:** Massive. 500 hours/min = 30,000 mins of video / min.
- **Egress:** Humongous. CDN traffic is Exabits.

## Scalability

### Storage
- **Retention:** Infinite. (Unless user deletes).
- **Growth:** 1 PB/day of *new* content gen. 
- **Tiering:** Essential. Viral videos on SSD/Edge. 10-year old vlog on Tape/Cold Store.

## Availability

### Uptime
- **Target:** 99.99% for viewing.
- **Ingest:** 99.9% (Okay if upload fails occasionally).

## Reliability

### Durability
- **Master Files:** 11 9s. Never lose the original upload.
- **Transcoded Files:** Can be regenerated from Master, so lower durability (One zone) is acceptable to save cost.

## Efficiency

### Cost
- **Transcoding:** Compute heavy. Use Spot Instances (Preemptible VMs).
- **Bandwidth:** The #1 cost. Optimize codecs (AV1/VP9) to save 20% bits.

## Security

### Content Protection
- **Digital Rights Management (DRM):** Widevine/FairPlay.
- **Content ID:** Fingerprinting audio/video to detect piracy.
- **Privacy:** Unlisted/Private videos must be strictly access controlled.

## Output Checklist

✔ **Tiered Storage:** Critical for managing PBs of "Long Tail" content  
✔ **Compute Cost:** Using Spot Instances for transcoding queue  
✔ **Durability:** Distinction between Master (High) and Derivative (Lower) durability  
✔ **Safety:** Content ID fingerprinting mechanism
