# Step 4 → High Level Design (HLD)

## Goal
System architecture for Photo Storage

## Architecture Diagram

```
       ┌───────────────┐
       │ Mobile App    │
       │ (Camera Roll) │
       └───────▲───────┘
               │
      ┌────────┴─────────┐
      │ HTTPS (Upload)   │
      ▼                  ▼
┌──────────────┐   ┌──────────────┐
│  API Gateway │   │  Upload Svc  │ ◄── Handling 10MB chunks
└─────┬────────┘   └──────┬───────┘
      │                   │
┌─────▼──────┐     ┌──────▼───────┐
│ Metadata   │     │  Raw Store   │
│ Service    │     │  (S3 Hot)    │
└─────┬──────┘     └──────┬───────┘
      │                   │
┌─────▼──────┐     ┌──────▼───────┐     ┌──────────────┐
│ Photo DB   │     │ Msg Queue    │────►│ Processor    │
│ (Cassandra)│     │ (Kafka)      │     │ Workers      │
└────────────┘     └──────────────┘     └──────┬───────┘
                                               │
                                       ┌───────▼───────┐
                                       │ Derived Store │
                                       │ (Thumbnails)  │
                                       └───────┬───────┘
                                               │
                                       ┌───────▼───────┐
                                       │ Search Index  │
                                       │ (Elastic)     │
                                       └───────────────┘
```

## Component Breakdown

### 1. Upload Service
- **Direct-to-S3:** Generates SignedURL. Client uploads directly to Storage to save App Server bandwidth.
- **Resumable:** Handles network drops.

### 2. Processing Pipeline (Async)
- **Trigger:** Topic `NewPhotoUploaded`.
- **Stages:**
  1. **Sanity:** Check format, virus scan.
  2. **Resize:** Gen thumbnails.
  3. **Extract:** EXIF (Date, GPS).
  4. **AI:** Object detection ("Sunset", "Cat").
- **Output:** Writes Thumbnails to S3, Metadata to DB, Tags to Search Index.

### 3. Metadata Service (Gallery View)
- **Query:** `GetPhotos(UserID, Cursor=2024-01-01)`.
- **DB:** Cassandra/DynamoDB. Optimized for strict Time-Range queries.
- **Response:** JSON list of PhotoIDs + ThumbnailURLs.

### 4. Search Service
- **Inverted Index:** `Tag:Cat -> [Photo1, Photo2]`.
- **Geo Index:** QuadTree for Map View.

## Data Flows

### Flow: Upload & Process
1. App requests upload URL from API.
2. App PUTs image to S3.
3. API pushes event to Kafka.
4. **Worker** grabs image.
   - Resizes -> Saves `thumb_small.jpg` to S3.
   - reads EXIF -> Date: 2025.
   - calls Vision API -> Labels: ["Beach"].
5. **Worker** writes row to **Photo DB** and **Search Index**.

### Flow: Viewing Gallery
1. App requests `GET /photos`.
2. Meta Svc queries DB: `SELECT * FROM photos WHERE user_id=X ORDER BY date DESC LIMIT 50`.
3. Returns URLs.
4. App fetches images from CDN.

## Output Checklist

✔ **Architecture:** Async Processing Pipeline (Kafka)  
✔ **Upload:** Presigned URL Strategy  
✔ **Read:** Optimized Metadata Service for Timeline  
✔ **Search:** Indexed tagging integration
