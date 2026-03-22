# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Netflix-like Service

## Performance Requirements

### Latency
- **Start-up Time (TTFB):** < 2 seconds.
- **Buffering Ratio:** < 1% of play time.
- **Failover:** If CDN A is slow, switch to CDN B instantly.

### Throughput
- **Egress:** Massive. (Millions of concurrent 4K streams).
- **Ingress:** Low frequency, high volume (Large file uploads).

## Scalability

### Users
- **200 Million Subscribers.**
- **Peak Concurrency:** 20% of users active (40M concurrent streams).

### Storage
- Library: 10,000 Titles.
- **Versions:** Each title has 50+ versions (Codecs x Resolutions x Audio Lang x Subtitles).

## Availability

### Uptime
- **Target:** 99.99% for Playback API.
- **CDN Availability:** 100% (Multi-CDN strategy).
- **Region Isolation:** US-East outage should not affect EU users.

## Reliability

### Data Integrity
- No corrupted frames.
- **DRM:** Keys must exactly match content.

## Efficiency (Cost)

### Bandwidth Optimization
- **Per-Title Encoding:** Don't use 5Mbps for "My Little Pony" (Animation compresses well). Use 2Mbps.
- Save 20% bandwidth = Save Millions of dollars.

## Security

### Content Protection (DRM)
- **Widevine (Google), FairPlay (Apple), PlayReady (Microsoft).**
- Token-based authentication for CDN URLs.
- Geo-blocking (Licensing restrictions).

## Consistency

### Metadata
- Eventual consistency ok for "View Count".
- Strong consistency for "Is Subscription Active?".

## Output Checklist

✔ **Buffering:** Strict <1% KPI  
✔ **Cost:** Per-Title Encoding mentioned  
✔ **Security:** Widevine/FairPlay DRM mandated  
✔ **Availability:** Multi-CDN requirement
