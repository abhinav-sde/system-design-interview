# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Video Content Platform (like TikTok, YouTube Shorts, Reels)

## Core Use Cases

### Content Consumption (Viewers)
- Infinite vertical scrolling feed
- Video playback (auto-play, loop)
- Interaction (Like, Comment, Share)
- Search videos (hashtags, sounds, captions)

### Content Creation (Creators)
- Upload short videos (15s - 60s)
- Edit tools (filters, trimming, text)
- Add Music/Sound tracks
- Publish with captions/tags

### Social & Discovery
- Follow creators
- "For You" personalized algorithmic feed
- "Trending" sounds/challenges
- User profiles

## Core Features (MVP)

✅ Video Upload & Transcoding  
✅ Adaptive Bitrate Streaming  
✅ Algorithmic Feed (Recommendation Engine)  
✅ User Profiles & Follows  
✅ Engagement (Likes/Comments)  

## Optional Features (Nice-to-Have)

⭐ Live Streaming  
⭐ Duet / Remix functionality  
⭐ Creator Monetization (Funds/Ads)  
⭐ Video Analytics dashboard  
⭐ Direct Messaging  

## Scope Boundaries

### In Scope
- Heavy video processing pipeline
- Content Delivery Network (CDN) strategy
- Recommendation system architecture
- Metadata storage

### Out of Scope
- Music licensing management system (Complex legal)
- Long-form video (YouTube style) - Optimization for short-form
- Ad bidding platform details

## Example Clarification Questions

**Q1:** Is it short-form (TikTok) or long-form (YouTube)?  
**A:** Short-form. Focus on fast loading, infinite scroll, and mobile-first.

**Q2:** How fast should uploads be visible?  
**A:** Within minutes. Transcoding takes time.

**Q3:** Do we store original quality?  
**A:** Yes, store raw file in cold storage, serve optimized versions.

**Q4:** What dictates the feed?  
**A:** 100% Recommendation AI. Not just follower graph.

## User Workflows

### Workflow 1: Upload Video
```
User → Record/Edit → Upload Raw File → 
Server Acknowledge → Async Transcoding → 
Ready for Distribution
```

### Workflow 2: Watch Feed
```
User Opens App → Request Recommendation → 
Get list of Video URLs → Pre-buffer first 3 videos → 
Play → Swipe → Play Next
```

### Workflow 3: Remix/Duet
```
User selects source video → Record split screen → 
Server composites audio/video → Upload as new video
```

## Key Challenges specific to Video
1.  **Bandwidth Cost:** Video data is massive. Efficiency is money.
2.  **Latency:** "Instant start" playback is non-negotiable for UX.
3.  **Processing:** Transcoding millions of uploads requires massive compute.
4.  **Copyright:** Detecting licensed music/content automatically.

## Output Checklist

✔ **Format:** Short-form focus defined  
✔ **Discovery:** Algorithm-first (For You) vs Graph-first  
✔ **Infrastructure:** Heavy emphasis on Processing/CDN  
✔ **Creation:** Upload & Transcoding flow
