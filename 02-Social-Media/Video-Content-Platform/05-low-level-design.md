# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Video Processing and Recommendations

## Database Schema

### Video Metadata (Cassandra)
Optimized for lookups by ID and User.

```cql
CREATE TABLE videos (
    video_id UUID PRIMARY KEY,
    user_id UUID,
    title TEXT,
    description TEXT,
    s3_url_raw TEXT,
    s3_url_hls TEXT, -- Master playlist URL
    status TEXT, -- PROCESSING, READY, FAILED
    stats_views COUNTER,
    stats_likes COUNTER,
    created_at TIMESTAMP
);

CREATE TABLE user_videos (
    user_id UUID,
    video_id UUID,
    created_at TIMESTAMP,
    PRIMARY KEY (user_id, created_at)
) WITH CLUSTERING ORDER BY (created_at DESC);
```

### Recommendation Events (Kafka -> Data Lake)
Log every interaction to train ML models.

```json
{
  "event_type": "watch_time",
  "user_id": "u123",
  "video_id": "v999",
  "duration_ms": 15000,
  "percentage_watched": 0.85,
  "timestamp": 1678900000
}
```

## API Design

### Resume-able Upload (TUS Protocol)
Standard protocol for stable large file uploads.

```http
POST /files/ upload
Tus-Resumable: 1.0.0
Upload-Length: 50000000
Upload-Metadata: filename dGlrdG9rLm1wNA==

Response:
Location: https://upload.tiktok.com/files/abcdef
```

### Feed API
```http
GET /api/v1/feed?cursor=abcd123
Response:
{
  "items": [
    {
      "id": "v1",
      "video_url": "https://cdn.tt.com/v1/master.m3u8",
      "author": { ... },
      "stats": { "likes": 5000 }
    }
  ],
  "next_cursor": "wxyz789"
}
```

## Video Processing Pipeline (DAG)

Using **Workflow Engine** (e.g., Temporal / Airflow).

```python
@workflow.defn
class VideoProcessingWorkflow:
    @workflow.run
    async def run(self, input_file):
        # 1. Inspect
        meta = await activities.ffprobe(input_file)
        
        # 2. Parallel Transcoding
        resolutions = ['360p', '720p', '1080p']
        promises = []
        for res in resolutions:
            promises.append(activities.transcode(input_file, res))
            
        # 3. Wait for all
        outputs = await asyncio.gather(*promises)
        
        # 4. Generate HLS Manifest
        master_playlist = await activities.create_hls_manifest(outputs)
        
        # 5. Extract Embeddings (for Search/Recs)
        embedding = await activities.extract_embedding(input_file)
        await activities.save_vector(embedding)
        
        return master_playlist
```

## Adaptive Bitrate Streaming (HLS)

**Manifest File (`master.m3u8`):**
```text
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
360p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1400000,RESOLUTION=1280x720
720p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2800000,RESOLUTION=1920x1080
1080p.m3u8
```

**Client Logic (ExoPlayer/AVPlayer):**
1. Download `master.m3u8`.
2. Measure current network bandwidth.
3. Select best resolution (e.g., 720p).
4. Download `.ts` chunks for 720p.
5. If network drops, switch to 360p for next chunk.

## Recommendation System Design

### Two-Tower Architecture
Common in industry (YouTube/Netflix).

1. **User Tower:** Takes User History, Demographics -> Outputs User Vector.
2. **Item Tower:** Takes Video Content, Tags -> Outputs Item Vector.
3. **Serving:** Calculate Dot Product (Similarity) between User Vector and millions of Item Vectors.
4. **Optimization:** Use **Approximate Nearest Neighbor (ANN)** index (FAISS) to do this in < 10ms.

## Output Checklist

✔ **Schema:** Cassandra & Interaction logs  
✔ **Upload:** TUS Protocol for reliability  
✔ **Pipeline:** DAG-based processing (Temporal) code  
✔ **Streaming:** HLS Manifest structure  
✔ **Recs:** Two-Tower ML Architecture explained
