# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Transcoding DAG and Optimization

## Directed Acyclic Graph (DAG) for Video

Video processing is not linear. It's a graph.
**Tasks:**
A: Validate
B: Extract Audio
C: Split Video
D: Analyze Content ID (depends on B, C)
E: Transcode 1080p (depends on C)
F: Transcode 720p (depends on C)
G: Merge & Manifest (depends on E, F)

**Implementation:**
- **Celery / Airflow / AWS Step Functions**.
- **State:** Stored in Redis/DynamoDB (`Job_123: {Task_A: Done, Task_B: InProg}`).

## Bitrate Ladders (Per-Title Encoding)

**Naive:** Encode every video at 5 Mbps for 1080p.
- **Action Movie:** 5 Mbps looks blocky (Needs 8 Mbps).
- **Slide Presentation:** 5 Mbps is waste (Needs 1 Mbps).

**Optimization (Per-Title):**
1. Analyze complexity (Spatial/Temporal) of the first 1 min.
2. Determine optimal bitrate curve. (e.g., Simple cartoon -> Low bitrate).
3. **Savings:** Reduces storage and bandwidth by 30-50% without quality loss.

## Content ID (Fingerprinting)

**Audio Fingerprinting (Shazam-style):**
- Spectrogram -> Identify peaks (freq, time).
- Hash pairs of peaks.
- Match against DB of billions of hashes.
- **Robustness:** Must work even if pitch-shifted or background noise added.

**Video Fingerprinting:**
- Extract Keyframes.
- Semantic Hash (Perceptual Hash).
- Detects framed/mirrored/cropped re-uploads.

## Thumbnails (The Click Driver)
**Requirement:** Generate "Best" thumbnail.
**Approach:**
- Simple: Take frame at 50%.
- ML: Score frames based on:
  - Face visibility (Smiles).
  - Blur check.
  - Contrast.
  - "Clickability" prediction.

## Output Checklist

✔ **Workflow:** DAG Task dependency management  
✔ **Optimization:** Per-Title Encoding (Netflix/YouTube tech)  
✔ **Safety:** Audio/Video fingerprinting robustness  
✔ **ML:** "Best Thumbnail" selection logic
