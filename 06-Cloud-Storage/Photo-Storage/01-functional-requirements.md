# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Cloud Photo Storage Service (like Google Photos, iCloud Photos, Flickr)

## Core Use Cases

### User Facing
- **Auto-Backup:** Automatically upload photos/videos from Mobile Camera Roll.
- **Gallery:** View photos sorted by Date.
- **Search:** "Beach", "Dog", "Paris" (AI/Metadata search).
- **Sharing:** Create Shared Albums.

### System Facing
- **Processing:** Transcode videos, generate thumbnails (Small, Medium, Large).
- **Organization:** Geo-tagging and EXIF extraction.
- **Optimization:** Compress images for "High Quality" (Free tier logic).

## Core Features (MVP)

✅ Image/Video Upload pipeline  
✅ Thumbnail Generation Service  
✅ Timeline View (Reverse Chronological)  
✅ Blob Storage (S3)  
✅ Metadata (EXIF) Indexing  

## Optional Features (Nice-to-Have)

⭐ Semantic Search (CLIP models for "Baby smiling")  
⭐ Face Grouping (Cluster "My Mom")  
⭐ Memories ("On this day")  
⭐ Photo Editor (Crop/Filter)  

## Scope Boundaries

### In Scope
- Read-heavy Gallery view.
- Massive writes (Backup).
- Search capabilities.

### Out of Scope
- Professional Editing (Lightroom cloud).
- Social Network features (Likes/Comments feed is secondary).

## Example Clarification Questions

**Q1:** Resolution?  
**A:** Store Originals (RAW/4K). But verify if we need to store compressed copies for web view (Yes).

**Q2:** Latency?  
**A:** Upload can be background (async). Read (Gallery) must be fast (< 200ms).

**Q3:** Scale?  
**A:** 1 Billion Users. 10 Billion photos uploaded/day (New Years Eve peak).

**Q4:** Storage Tiering?  
**A:** Yes. Users rarely view photos from 5 years ago. Cold storage optimization is needed.

## User Workflows

### Workflow 1: Backup (Write)
```
Phone detects wifi.
Uploads `IMG_001.jpg` (10MB).
Server acknowledges.
Server Async Job: 
  - Extract EXIF (Date: 2025-01-01, Loc: NY).
  - Generate Thumbnails (256px, 1080px).
  - Run ML Labeling ("Cat", "Indoors").
```

### Workflow 2: Gallery Load (Read)
```
User opens app. Requests "Photos from Dec 2025".
Server queries Metadata DB by `owner_id` + `date_taken`.
Returns list of Thumbnail URLs.
App loads thumbnails from CDN.
```

## Key Challenges specific to Photos
1.  **Write Volume:** It's write-heavy (Write Once, Read rarely). Unlike Twitter (Write rarely, read often).
2.  **Storage Costs:** Storing PB of data that is never accessed.
3.  **Search:** Searching visual content (Pixels -> Semantics).

## Output Checklist

✔ **Write-Heavy:** Backup reliability focus  
✔ **Preprocessing:** Async thumbnail/ML generation  
✔ **Cost:** Tiering requirement identified  
✔ **Search:** Metadata + AI search scope
