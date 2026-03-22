# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for UGC Platform

## 1. Encoding: Hardware (ASIC) vs Software (CPU/GPU)

### Option A: Software (CPU - x264/ffmpeg)
**Pros:** Flexible. Highest quality (two-pass). Easy to update codecs.
**Cons:** Slow. Expensive at scale.

### Option B: Hardware (NVENC / Custom ASIC) - (Chosen for Scale)
**Pros:** 50x faster. 10x cheaper per stream.
**Cons:** Lower visual quality (sometimes). Fixed feature set.
**Verdict:** YouTube built "Argos" chips. Startups use CPU/GPU.

## 2. Storage: S3 vs Custom DFS

### Option A: S3 (Cloud)
**Pros:** Easy. Infinite scale.
**Cons:** Retrieval costs ($$$). Latency variability.

### Option B: Custom DFS (Colossus/Haystack) - (Chosen by Giants)
**Pros:** Optimized for "WORM" (Write Once Read Many). No API fees.
**Cons:** Engineering nightmare.
**Verdict:** Use S3 for MVP. Build custom storage when you hit Exabyte scale.

## 3. Upload: Resumable (Offset) vs Multi-part

### Option A: Simple POST
**Pros:** Simple.
**Cons:** Fails on 1GB file.

### Option B: Resumable with Offset - (Chosen)
**Mechanism:** Client asks `HEAD /upload`. Server says `Received-Bytes: 500`. Client sends bytes `500-End`.
**Pros:** Robust on mobile networks.

## 4. Metadata: SQL vs NoSQL

### Option A: SQL (MySQL)
**Pros:** Relations (User -> Videos).
**Cons:** Video View Counters are write-heavy. Schema changes hard.

### Option B: NoSQL (Vitess / BigTable) - (Chosen)
**Pros:** Schemaless (good for variable metadata). Massive write throughput for counters.
**Verdict:** YouTube uses Vitess (MySQL sharding wrapper) because relations are still important, but scale is vital.

## Output Checklist

✔ **Compute:** CPU vs ASIC tradeoff for encoding  
✔ **Storage:** Build vs Buy decision at Exabyte scale  
✔ **Upload:** Resumable protocol necessity  
✔ **DB:** Handling write-heavy view counters (Vitess)
