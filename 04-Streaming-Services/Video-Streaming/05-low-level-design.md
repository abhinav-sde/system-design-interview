# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Transcoding (Archer) and Playback

## Transcoding: Parallel Execution
We cannot encode a 2-hour 4K movie on one machine (Takes days).

**Solution: Chunk-Based Parallelism**

```python
def transcode_workflow(master_file):
    # 1. Inspection / Complexity Analysis
    complexity_map = analyze_complexity(master_file)
    
    # 2. Split (GOP aligned)
    # Don't just split at minute 5. Split at Scene Change.
    chunks = splitter.create_chunks(master_file, complexity_map)
    
    # 3. Fan-out
    job_ids = []
    for chunk in chunks:
        # Each chunk is 1-5 mins
        job = worker_pool.submit(encode_chunk, chunk, profiles=["4k_h265", "1080p_h264"])
        job_ids.append(job)
        
    # 4. Wait & Assemble
    encoded_chunks = wait_all(job_ids)
    
    # 5. Package (MP4 -> DASH segments)
    manifest = packager.create_mpd(encoded_chunks)
    return manifest
```

## Adaptive Bitrate Streaming (DASH/HLS)

**Sequence of files on CDN:**
- `movie_1080p_001.m4s` (0:00-0:04)
- `movie_1080p_002.m4s` (0:04-0:08)
- `movie_720p_001.m4s`
- ...

**Manifest (`.mpd` XML):**
Map describing availability of streams.
```xml
<AdaptationSet mimeType="video/mp4" codecs="avc1.640028">
    <Representation id="1080p" bandwidth="5000000" width="1920" height="1080">
        <BaseURL>http://cdn.net/1080p/</BaseURL>
        <SegmentTemplate media="seg_$Number$.m4s" initialization="init.mp4"/>
    </Representation>
    <Representation id="720p" bandwidth="2500000" width="1280" height="720">
        ...
    </Representation>
</AdaptationSet>
```

## DRM License Flow

**Widevine (Google):**
1. **Packaging:** Content Key (CEK) encrypts video.
2. **Metadata:** Content ID (KID) + PSSH (Protection System Specific Header) embedded in file.
3. **Playback:**
    - Player finds PSSH.
    - Player sends PSSH + User Token to **License Server**.
    - Server verifies Token.
    - Server decodes PSSH -> Gets KID -> Lookups CEK.
    - Server encrypts CEK with device's public key.
    - Returns License.
    - Player decrypts hardware-level.

## Data Schema (Assets)

```sql
CREATE TABLE assets (
    asset_id UUID,
    title TEXT,
    original_file_path TEXT,
    state VARCHAR(20), -- UPLOADED, PROCESSING, LIVE
    metadata JSONB, -- { "cast": [], "genres": [] }
    drm_key_id UUID
);

CREATE TABLE videos (
    video_id UUID,
    asset_id UUID,
    resolution VARCHAR,
    codec VARCHAR,
    bitrate INT,
    s3_path_template TEXT -- "s3://bucket/{id}/seg_$n.m4s"
);
```

## Output Checklist

✔ **Transcoding Code:** Parallel chunking logic  
✔ **Protocol:** DASH Manifest XML structure  
✔ **Security:** Detailed DRM License exchange flow  
✔ **Schema:** Asset/Video relationship
