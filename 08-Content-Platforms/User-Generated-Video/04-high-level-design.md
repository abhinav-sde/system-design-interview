# Step 4 → High Level Design (HLD)

## Goal
System architecture for Video Upload and Distribution

## Architecture Diagram

```
       ┌───────────────┐        ┌───────────────┐
       │ Creator       │        │ Viewer        │
       └───────▲───────┘        └───────▲───────┘
               │                        │ Streaming
      ┌────────▼─────────┐      ┌───────▼───────┐
      │ Upload Service   │      │ CDN (Edge)    │
      │ (Resumable)      │      │               │
      └────────┬─────────┘      └───────▲───────┘
               │                        │
      ┌────────▼─────────┐      ┌───────┴───────┐
      │ Original Storage │      │ Transcoded    │
      │ (S3 Temporary)   │      │ Storage (S3)  │
      └────────┬─────────┘      └───────▲───────┘
               │                        │
      ┌────────▼─────────┐      ┌───────┴───────┐
      │ Orchestrator /   │      │ Packaging Svc │
      │ Workflow Engine  │─────►│ (HLS/DASH)    │
      └────────┬─────────┘      └───────────────┘
               │
      ┌────────┴────────────────────────────────┐
      │          Compute Cluster (Workers)      │
      │ ┌──────────┐ ┌──────────┐ ┌──────────┐  │
      │ │Encoder   │ │Thumb Gen │ │Content ID│  │
      │ └──────────┘ └──────────┘ └──────────┘  │
      └─────────────────────────────────────────┘
```

## Component Breakdown

### 1. Upload Service
- **Type:** Pre-signed URL generater.
- **Protocol:** HTTP (Resumable Uploads via offset).
- **Storage:** Writes to a "Landing Bucket" (S3 IA).

### 2. Workflow Orchestrator (DAG Engine)
- **Role:** Manages the lifecycle of a video processing job.
- **DAG (Directed Acyclic Graph):**
  1. Validate File.
  2. Parallel Split (Chunking).
  3. Transcode Chunks (1080p, 720p).
  4. Merge Chunks.
  5. Content ID Check.
  6. Publish.

### 3. Compute Cluster (Transcoders)
- **Hardware:** GPU-accelerated instances (NVENC) or ASIC (Argos).
- **Scaling:** Scales based on Queue Depth. Priority Queue (Verified Creators > New Users).

### 4. Content ID System (Fingerprinting)
- **Input:** Raw Video/Audio.
- **Process:** Generates Hashes (Fingerprints).
- **Database:** Checks against "Rights DB" (Sony, Universal).
- **Action:** Block, Monetize, or Track.

## Data Flows

### Flow: Upload Pipeline
1. Creator finishes upload. S3 Event -> **Orchestrator**.
2. **Orchestrator** splits video into 1-minute chunks.
3. Pushes 100 tasks to **SQS**.
4. **Workers** grab chunks, encode to H.264/VP9. Upload to "Transcoded Bucket".
5. **Orchestrator** validates all chunks are done.
6. Calls **Packager** to create HLS Manifest (`original.m3u8`).
7. Updates **Metadata DB** status: `PROCESSING` -> `LIVE`.

### Flow: Playback
1. Viewer requests Video ID 123.
2. API returns CDN URL for `manifest.m3u8`.
3. Viewer Player logic selects resolution.

## Output Checklist

✔ **Architecture:** DAG-based Workflow Engine for processing  
✔ **Parallelism:** Chunk-based parallel transcoding  
✔ **Safety:** Content ID integration point  
✔ **Delivery:** Origin vs Edge separation
