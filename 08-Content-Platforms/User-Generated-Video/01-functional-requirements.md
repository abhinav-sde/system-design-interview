# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a User Generated Content (UGC) Video Platform (like YouTube, TikTok, Vimeo)

## Core Use Cases

### Creator Facing (Upload)
- **Upload:** Users upload raw video files (various formats/codecs).
- **Processing:** System automatically transcodes to multiple resolutions (360p, 720p, 1080p).
- **Management:** Edit metadata (Title, Description, Tags).
- **Analytics:** View views, likes, retention graphs.

### Viewer Facing (Consumption)
- **Watch:** Stream video with adaptive bitrate.
- **Engagement:** Like, Comment, Subscribe.
- **Discovery:** Search and Home Feed (Recommendations).

## Core Features (MVP)

✅ Video Ingestion Pipeline (Upload -> Transcode -> Store)  
✅ Adaptive Streaming (HLS/DASH)  
✅ Metadata Database (Video info)  
✅ Content ID (Copyright check)  
✅ User/Channel features  

## Optional Features (Nice-to-Have)

⭐ Live Streaming (Out of scope - Covered in Category 04)  
⭐ Monetization/Ads  
⭐ Shorts/Vertical Video  
⭐ Auto-Captions (ML)  

## Scope Boundaries

### In Scope
- The "YouTube" core experience.
- Handling massive concurrency of *uploads* (Creators).
- Handling massive concurrency of *reads* (Viewers).

### Out of Scope
- Detailed Recommendation Algorithms (This is a separate ML track, but we will touch on the System Design aspect).
- Payment processing for Creators.

## Example Clarification Questions

**Q1:** Latency?  
**A:** Upload processing can be async. It's okay if a dense 4K video takes 5 mins to process. Playback start-up must be fast (< 2s).

**Q2:** Video Size Limit?  
**A:** 128GB per file (YouTube limit). 12 hours duration.

**Q3:** Deduplication?  
**A:** Yes, but more importantly **Copyright Detection**. If User A uploads a movie owned by Disney, flag it.

**Q4:** Scale?  
**A:** 2.5 Billion Users. 500 hours of video uploaded **per minute**.

## User Workflows

### Workflow 1: Upload (Creator)
```
Creator selects MP4 file.
Client chunks file & uploads to "Ingest Server".
Server acknowledges "Received".
Server queues "Processing Job".
Job running: Transcode -> Gen Thumbnails -> Index Search -> Check Copyright.
Notification: "Your video is ready".
```

### Workflow 2: Watch (Viewer)
```
Viewer visits /watch?v=123.
Browser requests "Manifest File" (.m3u8).
Player measures bandwidth (10 Mbps).
Player fetches 1080p chunks from CDN.
```

## Key Challenges specific to UGC
1.  **Ingest Scale:** Handling massive write throughput of large blobs.
2.  **Long Tail:** 90% of videos have < 100 views. 0.1% have 100M views. Caching strategy must adapt.
3.  **Content Safety:** Moderation (Violence/Copyright) at scale.

## Output Checklist

✔ **Pipeline:** Asynchronous Transcoding pipeline is the core write path  
✔ **Safety:** Content ID/Moderation requirement  
✔ **Storage:** Handling "Long Tail" storage costs  
✔ **Scale:** 500 hours/min ingest rate
