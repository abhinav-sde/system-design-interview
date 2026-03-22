# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Geohashing and Storage Lifecycle

## Geohashing for Map View

**Requirement:** Show "Photos on a Map". Cluster them when zoomed out.
**Data Structure:** **QuadTree** or **S2 Geometry**.

**Implementation:**
1. **S2 Cells:** Google's library.
2. `Lat, Long` -> `CellID` (64-bit int).
3. **Levels:**
   - Level 30 (cm resolution) -> Store in DB.
   - Level 10 (City resolution) -> Used for Clustering.

**Query:**
"Show photos in Viewport (Lat1, Long1, Lat2, Long2)":
1. Cover viewport with S2 Cells.
2. Query: `SELECT * FROM photos WHERE s2_cell_id IN (...)`.

## Storage Optimization (Lifecycle)

**S3 Lifecycle Policies:**
- T=0: Upload to **Standard**. (Access latency: ms).
- T+30 days: Move Original to **Standard-IA** (Infrequent Access). (Cheaper storage, retrieval fee).
- T+1 Year: Move Original to **Glacier Instant**.
- **Thumbnails:** Always stay in **Standard**. (We need them for gallery view).

**Logic:**
When user clicks "Edit" on a 2-year old photo:
1. Gallery shows Thumbnail (Fast).
2. App requests Original.
3. S3 retrieves from Glacier (ms latency for Instant tier).
4. Editor opens.

## Database Schema (Cassandra)

Using Wide-Column Store for Time-Series data.

```sql
CREATE TABLE user_photos (
    user_id UUID,
    taken_time TIMESTAMP,
    photo_id UUID,
    s3_bucket TEXT,
    s3_key TEXT,
    width INT,
    height INT,
    -- Denormalized Metadata needed for grid view
    is_video BOOLEAN,
    duration INT,
    PRIMARY KEY ((user_id), taken_time, photo_id)
) WITH CLUSTERING ORDER BY (taken_time DESC);
```

**Why Cassandra?**
- Sharded by `user_id` (Partition Key).
- Sorted by `taken_time` on disk.
- Very fast `LIMIT 50` queries for infinite scroll.

## Thumbnail Generation (Lambda/Serverless)

Avoid managing EC2 fleet for bursts.
**AWS Lambda:**
- Trigger: S3 Object Created.
- Code (Python Pillow/OpenCV):
  ```python
  img = Image.open(s3_stream)
  img.thumbnail((256, 256))
  out_buffer = BytesIO()
  img.save(out_buffer, format="JPEG")
  s3.put_object(Bucket="thumbs", Key=..., Body=out_buffer)
  ```
- **Scale:** Auto-scales from 0 to 10,000 concurrent functions.

## Output Checklist

✔ **Geo:** S2 Cell integration for Map View  
✔ **Storage:** Lifecycle Policies (Hot/Warm/Cold) detailed  
✔ **Schema:** Cassandra Clustering Key for chronological sort  
✔ **Compute:** Serverless approach for Thumbnail generation
