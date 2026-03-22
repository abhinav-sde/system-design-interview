# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Video Platform

## Performance Requirements

### Latency
- **Time to First Byte (TTFB):** < 100ms (Video start)
- **Upload processing:** < 1 minute (for 60s video)
- **Feed Refresh:** < 200ms
- **Buffering:** Zero buffering events during playback (Adaptive bitrate)

### Throughput
- **Viewers:** 100 Million DAU
- **Uploads:** 5 Million videos/day
- **Stream:** 10 Billion video views/day

## Scalability

### Storage (The Beast)
- Videos are huge. Scale must handle Petabytes of new data daily.
- Metadata (Tags, vector embeddings) scales with video count.

### Compute
- Transcoding is CPU/GPU intensive.
- Recommendation Inference must happen in real-time for millions of users.

## Availability

### Uptime
- **Target:** 99.9%
- **CDN:** Multi-CDN strategy required. If one CDN fails, failover instantly.
- **Read Availability:** Critical. Users must always see *some* video (fallback to trending if personalization fails).

## Consistency

### Eventual Consistency
- **View Counts:** Can be approximate and lag by minutes.
- **Uploads:** It's okay if a video takes a moment to appear in search.
- **Profile:** Updates can propagate slowly.

## Efficiency (Cost)

### Bandwidth optimization
- Saving 10% on bandwidth = Millions of dollars.
- **Codecs:** Use H.265 / VP9 / AV1 where supported.
- **Mobile Data:** Don't download 1080p for a user on 3G.

## User Experience

### Pre-fetching
- App must download the *next* video while user is watching the *current* one.
- 10ms delay in scroll feels "broken" in TikTok-like apps.

## Safety & Compliance

### Content Moderation
- **Automated:** Hash matching for known bad content.
- **AI:** Frame-by-frame analysis for nudity/violence.
- **Region Lock:** Comply with local laws (GDPR, etc.)

## Output Checklist

✔ **Latency:** "Instant Play" requirement  
✔ **Cost:** Bandwidth efficiency focus  
✔ **Availability:** Multi-CDN strategy  
✔ **UX:** Pre-fetching strategy mandatory  
✔ **Scale:** Processing throughput targets
