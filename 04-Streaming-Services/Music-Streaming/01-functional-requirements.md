# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Music Streaming Service (like Spotify, Apple Music)

## Core Use Cases

### User Facing (Listener)
- **Playback:** Stream 40M songs, on-demand.
- **Playlists:** Create, share, and collaborate.
- **Discovery:** "Discover Weekly", Artist Radio.
- **Offline:** Download for flights.

### System Facing
- **Rights Management:** Calculate royalties per play (Complex label deals).
- **Search:** Search by lyrics, artist, genre.

## Core Features (MVP)

✅ Audio Player (Gapless Playback)  
✅ Playlist Management  
✅ Search & Recommendation Engine  
✅ DRM (FairPlay/Widevine)  
✅ Social Graph (Friend Activity)  

## Optional Features (Nice-to-Have)

⭐ Lyrics Sync (Karaoke)  
⭐ Podcast support  
⭐ Hi-Fi (Lossless) Audio  
⭐ Concert Tickets integration  
⭐ Upload local files  

## Scope Boundaries

### In Scope
- Low latency audio streaming.
- Mobile & Desktop clients.
- Personalized recommendations.

### Out of Scope
- Music Production/DAW features.
- Video support (Music Videos) - Secondary.
- Live Radio broadcasting.

## Example Clarification Questions

**Q1:** Latency?  
**A:** "Instant". Audio files are small. < 500ms TTFB.

**Q2:** Audio Quality?  
**A:** Adaptive. Low (24kbps) to High (320kbps Ogg/AAC). Maybe Lossless (FLAC).

**Q3:** Connectivity?  
**A:** Must handle spotty connections (Subway tunnels) aggressively via caching.

**Q4:** Scale?  
**A:** 500M Users. 100M Tracks.

## User Workflows

### Workflow 1: Play "Bohemian Rhapsody"
```
User taps Play → App checks Cache
If Miss: Request Encrypted Chunk from CDN
Decrypt → Decode (Ogg Vorbis) → Audio Buffer
Gapless: Pre-fetch next song in playlist ending 10s of current song.
```

### Workflow 2: Discover Weekly
```
Batch Job runs Sunday Night.
Analyzes User history + Collaborative Filtering.
Generates list of 30 Song IDs.
Pushes to User's "Discover Weekly" Playlist bucket.
```

## Key Challenges specific to Audio
1.  **Gapless Playback:** No silence (0ms) between tracks (Pink Floyd albums).
2.  **Caching:** Audio is small enough to cache extensively on device (1GB = 300 songs).
3.  **Rights:** Royalty calculations are legally binding and complex.

## Output Checklist

✔ **Type:** Audio Streaming  
✔ **UX:** Gapless playback requirement  
✔ **Business:** Royalty calculation identified  
✔ **Scale:** 500M users / 100M tracks
