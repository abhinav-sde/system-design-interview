# Step 4 → High Level Design (HLD)

## Goal
System architecture for VOD Platform

## Architecture Diagram

```
       ┌───────────────────────────────┐
       │       Client (TV/Phone)       │
       └──────────────▲────────────────┘
                      │
       ┌──────────────▼────────────────┐
       │         CDN Edge              │ ◄─── Video Chunks (.ts / .m4s)
       │    (ISP / Open Connect)       │
       └──────────────▲────────────────┘
                      │
           ┌──────────┴──────────┐
           │      Control Plane  │ ◄────── Heartbeats / Analytics
           │      (API Gateway)  │
           └──────────┬──────────┘
                      │
    ┌─────────────────┼────────────────────────┐
    │                 │                        │
┌───▼───┐         ┌───▼───┐               ┌────▼─────┐
│Asset  │         │User   │               │Playback  │ (DRM Licensing)
│Service│         │Service│               │Service   │
└───┬───┘         └───┬───┘               └────┬─────┘
    │                 │                        │
┌───▼───┐         ┌───▼───┐               ┌────▼─────┐
│AssetDB│         │UserDB │               │Verify Svc│
└───┬───┘         └───┬───┘               └──────────┘
    │                 │
    │            ┌────▼─────┐
    │            │History DB│ (Cassandra - Writes)
    │            └──────────┘
    │
┌───▼──────────────┐
│Ingestion Workflow│ ◄── Master File Upload
└────────┬─────────┘
         │
  ┌──────▼──────┐
  │  Transcoder │ (Split -> Encode -> Merge)
  └──────┬──────┘
         │
   ┌─────▼──────┐
   │Origin Store│ (S3 - Encrypted Chunks)
   └────────────┘
```

## Component Breakdown

### 1. Playback Service (The Conductor)
- **Manifest Generator:** Selects best CDN URL based on User IP.
- **DRM Signer:** Generates license tokens for Widevine/FairPlay.
- **Concurrency Check:** Ensures "No more than 2 screens watching".

### 2. Ingestion & Transcoding (The Factory)
- **Orchestrator:** Netflix Conductor / AWS Step Functions.
- **Steps:**
  1. Validate Master.
  2. Split into 5-minute segments.
  3. Parallel Encode (1000s of workers).
  4. Package (DASH/HLS) + Encrypt.
  5. Upload to S3.

### 3. Open Connect / CDN (The Fleet)
- **Appliances:** Hard drives placed INSIDE ISP data centers (Comcast, Verizon).
- **Pre-positioning:** During off-peak (4 AM), push "Stranger Things" to these boxes.
- **Result:** Hits local network, rarely the internet backbone.

### 4. User History Service (the Write Heavy part)
- **Heartbeats:** Client sends `POST /progress { time: 50s }` every 10s.
- **Volume:** 40M concurrent = 4M req/s.
- **DB:** Cassandra (Write Optimized).

## Data Flows

### Flow: New Movie Ingestion
1. Studio uploads `Movie.mov` (ProRes).
2. **Orchestrator** inspects file complexity.
3. determines **Per-Title Encoding** ladder (e.g., Simple cartoon = low bitrate, Action movie = high bitrate).
4. Splits video into chunks. Sends to **Transcoder Farm**.
5. Packages chunks into HLS/DASH.
6. **CDN Propagator** pushes new files to Edge nodes globally.

### Flow: User Presses Play
1. App calls `GET /playback/movie-123`.
2. **Playback Svc** checks Subscription & Geo.
3. Returns **Manifest URL** pointing to best CDN + DRM License URL.
4. Player downloads Manifest.
5. Player downloads Chunks from CDN.
6. Player calls DRM Server to decrypt.
7. Video plays.

## Output Checklist

✔ **Architecture:** CDN-centric design (Open Connect)  
✔ **Ingestion:** Parallel transcoding workflow  
✔ **Writes:** Heartbeat handling with Cassandra  
✔ **Security:** DRM Integration flow defined
