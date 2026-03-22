# Step 4 → High Level Design (HLD)

## Goal
System architecture for Video Platform (TikTok/YouTube Shorts)

## Architecture Diagram

```
┌────────────────────────────────────────────────────────┐
│                        CLIENTS                         │
│             Mobile App (Upload/View)                   │
└───────────────▲────────────────────────▲───────────────┘
                │                        │
       Video CDN│ (Akamai/Fastly)        │ API (JSON)
     ┌──────────▼─────────┐    ┌─────────▼─────────┐
     │  Edge Nodes (Cache) │    │   Load Balancer   │
     └────────────────────┘    │     (Layer 7)     │
                               └─────────┬─────────┘
                                         │
                               ┌─────────▼─────────┐
                               │    API Gateway    │
                               │  (Auth, RateLimit)│
                               └─────────┬─────────┘
          ┌──────────────────────────────┼──────────────────────────────┐
          │                              │                              │
  ┌───────▼───────┐              ┌───────▼───────┐              ┌───────▼───────┐
  │ Recommendation│              │   Video Svc   │              │   User Svc    │
  │    Service    │              │ (Upload/Meta) │              │ (Prof/Graph)  │
  └───────┬───────┘              └───────┬───────┘              └───────┬───────┘
          │                              │                              │
  ┌───────▼───────┐              ┌───────▼───────┐              ┌───────▼───────┐
  │  Vector DB    │              │  Blob Storage │              │   Graph DB    │
  │ (Pinecone/    │              │ (S3 - Raw/Proc)│              │ (Neo4j/SQL)   │
  │  Milvus)      │              └───────┬───────┘              └───────────────┘
  └───────────────┘                      │
                                 ┌───────▼───────┐
                                 │ Transcode Svc │
                                 │ (GPU Cluster) │
                                 └───────────────┘
```

## Component Breakdown

### 1. Unified API Gateway
- Routes traffic.
- Handles "Resume Upload" logic for large files.

### 2. Video Service (The Coordinator)
- **Uploads:** Generates Presigned URLs for S3.
- **Metadata:** Stores Title, Description, Tags in Cassandra.
- **State:** Tracks processing status (Uploading -> Processing -> Ready).

### 3. Transcoding Service (The Heavy Lifter)
- **Input:** Raw video (MOV/MP4, high bitrate).
- **Process:**
  - **Validation:** Check duration, format.
  - **Chunking:** Split into small segments (HLS/DASH).
  - **Encoding:** Convert to 360p, 720p, 1080p (H.264 & H.265).
  - **Thumbnails:** Generate animated WebP previews.
- **Output:** Upload processed segments to S3 Public Bucket.

### 4. Recommendation Engine (The Brain)
- **Candidate Generation:** "Find 1000 videos User X might like".
  - Collaborative Filtering (People like you watched...).
  - Content-Based (You like 'cats', here are 'cats').
- **Ranking:** specific ML model to sort candidates by probability of "Watch to End".
- **Storage:** Vector Database for embedding similarity search.

### 5. Content Delivery Network (CDN)
- **Strategy:** Multi-CDN (CloudFront + Akamai).
- **Caching:** Cache popular videos at the Edge.
- **Long-tail:** Fetch from Origin (S3) for obscure videos.

## Data Flow Examples

### Flow: Uploading a Video
1. App requests upload URL from **Video Service**.
2. App uploads file chunk-by-chunk to **S3 (Raw)**.
3. S3 triggers event -> **Transcoding Service**.
4. Transcoder processes video -> Saves to **S3 (Public)**.
5. Transcoder updates **Video Service** -> "Status: Ready".
6. **Video Service** publishes event -> **Recommendation Service** (Index this new video).

### Flow: Generating "For You" Feed
1. App calls `GET /feed/for-you`.
2. **Recommendation Service** fetches User Profile (Interests).
3. Queries **Vector DB** for similar videos.
4. Returns list of `[VideoID_1, VideoID_2...]`.
5. App calls **Video Service** for Metadata (URLs, Thumbnails).
6. App pre-fetches first 3 videos from **CDN**.

## Output Checklist

✔ **Architecture Diagram:** CDN-centric  
✔ **Transcoding:** Detailed flow (Raw -> HLS)  
✔ **Recommendation:** Logic explained (Candidate Gen -> Ranking)  
✔ **Flows:** Upload and Feed generation steps
