# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Video On-Demand (VOD) Service (like Netflix, Disney+, Prime Video)

## Core Use Cases

### User Facing (Viewer)
- **Playback:** Watch movies/TV shows in high quality (4K/HDR).
- **Discovery:** Browse Home Screen, Search, "Continue Watching".
- **Profiles:** Multiple user profiles per account.
- **Offline:** Download for offline viewing.

### Creator/Admin Facing (Studio)
- **Upload:** Ingest high-res master files (ProRes/DnXHR).
- **Management:** Metadata editing (Cast, Genre, Thumbnails).
- **Analytics:** View counts, Drop-off rates.

## Core Features (MVP)

✅ Video Player (Adaptive Bitrate)  
✅ Content Delivery Network (CDN) integration  
✅ Transcoding Pipeline  
✅ User/Device Management (DRM)  
✅ Watch History Service  

## Optional Features (Nice-to-Have)

⭐ Live Streaming (distinct from VOD)  
⭐ Interactive Content (Bandersnatch)  
⭐ Social Watch Parties  
⭐ AI-based skip intro/recap  
⭐ Subtitle/Dubbing generation  

## Scope Boundaries

### In Scope
- VOD (Pre-recorded content).
- Global distribution.
- Subscription management (simple check).

### Out of Scope
- Live Broadcasting (Sports) - Separate system (See Live-Streaming).
- Payment Processing (PCI compliance).
- Original content production workflows.

## Example Clarification Questions

**Q1:** Who uploads video?  
**A:** Professional Studios (Few uploaders, massive files) - unlike YouTube (Many uploaders, small files).

**Q2:** Latency requirement?  
**A:** Start-up time < 2s. Video lag is unacceptable.

**Q3:** Resolution support?  
**A:** Up to 4K HDR and Dolby Atmos audio.

**Q4:** Security?  
**A:** DRM (Digital Rights Management) is mandatory to prevent piracy.

## User Workflows

### Workflow 1: Playback
```
User clicks "Play" → App checks subscription
App requests "Manifest" (M3U8/MPD) from API
App measures bandwidth → Selects 1080p Chunk
Downloads Chunk from closest CDN Edge
Decryption (DRM) → Display
```

### Workflow 2: Ingestion
```
Studio uploads 100GB Master File to S3
Trigger Transcoding Workflow
Convert to: 
  - SD, HD, 4K (H.264, H.265)
  - Audio: Stereo, 5.1, Atmos
  - Encrypt with keys
Push to CDN Origin
```

## Key Challenges specific to Netflix-style
1.  **Bandwidth Costs:** Biggest expense. Optimization (Per-Title Encoding) is key.
2.  **Global Reach:** Serving users in low-bandwidth regions.
3.  **Burst Traffic:** "Stranger Things" release day = 100x traffic.

## Output Checklist

✔ **Type:** VOD (Not Live) defined  
✔ **Persona:** Studio-upload (High quality masters) vs UGC  
✔ **DRM:** Security requirement noted  
✔ **Scale:** 4K/HDR support
