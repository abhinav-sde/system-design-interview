# Step 3 → Estimate Scale

## Goal
Estimate capacity for Spotify (Global Scale)

## Storage Estimation (The Music Catalog)

### Songs
- **Count:** 100 Million tracks.
- **Avg Duration:** 3.5 mins.
- **File Size (High Quality):** 320 kbps ≈ 10 MB per song.
- **Versions:** Ogg (Spotify), AAC (Apple), FLAC (HiFi).
- **Multiplier:** ~4x versions.
- **Raw Storage:** 100M * 40MB = **4 PB (Petabytes)**.
- *Analysis:* Trivial storage compared to Video. Can store efficiently on S3.

## Bandwidth Estimation

### Streaming
- **DAU:** 200 Million.
- **Avg Listening:** 1 hour/day.
- **Avg Bitrate:** 160 kbps (Standard).
- **Data per User:** 160 kbps * 3600s = 576 Mb ≈ **72 MB**.
- **Total Egress:** 200M * 72 MB = **14.4 PB/day**.
- **Throughput:** 14.4 PB / 86400 ≈ **166 Gbps**.
- *Analysis:* 166 Gbps is surprisingly manageable (Video was 3 Tbps). Can use standard CDNs (CloudFront/Fastly) easily.

## Metadata & Search Scale

### User Data
- **Playlists:** 4 Billion.
- **Avg Playlist:** 20 songs.
- **Playlist Row:** `user_id, playlist_id, track_list[]`.
- **Storage:** 4B * 1KB = **4 TB** of Playlist Metadata. Heavy for SQL, good for Cassandra/Dynamo.

### Analytics (Royalty Log)
- **Streams/Day:** 200M users * 15 songs = **3 Billion streams/day**.
- **Log Entry:** `user, track, timestamp, duration, verified`.
- **Volume:** 3B * 100 bytes = 300 GB/day of detailed logs.

## Compute Infrastructure

### Audio Analysis (AI)
- **Features:** BPM, Key, Loudness, "Danceability".
- Run once per track.
- 100M tracks * 10s processing = Low sustained load.

### Recommendation (The Heavy Lift)
- Matrix Factorization on 500M users x 100M items.
- **Spark Clusters:** Massive job to compute vectors (User/Song embeddings).

## Output Checklist

✔ **Bandwidth:** 166 Gbps (Low compared to video)  
✔ **Storage:** 4PB Audio, 4TB Playlist Metadata  
✔ **Writes:** 3 Billion stream logs/day (High write throughput)  
✔ **Compute:** Focus on RecSys (Spark) rather than Encoding
