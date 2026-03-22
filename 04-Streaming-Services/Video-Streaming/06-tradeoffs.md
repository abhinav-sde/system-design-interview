# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for VOD

## 1. CDN: Buy vs Build (Open Connect)

### Option A: Public CDNs (Akamai/Cloudfront)
**Pros:** No CapEx. Pay as you go. Coverage everywhere.
**Cons:** Very expensive at Exabyte scale. Shared bandwidth (Performance varies).

### Option B: Private CDN / Open Connect (Chosen)
**Mechanism:** Manufacture 100TB appliances. Give them to ISPs (Comcast) for free.
**Pros:** Zero transit costs (Peering). 100% control.
**Cons:** Massive Hardware/Logistics team required.
**Verdict:** Netflix/YouTube scale mandates building. Everyone else buys.

## 2. Encoding: Constant vs Variable vs Per-Title

### Option A: CBR (Constant Bitrate)
*Rule:* "1080p must be 5 Mbps".
**Pros:** Predictable.
**Cons:** Wastes data on static scenes. Blocks on action scenes.

### Option B: Per-Title Encoding (Chosen)
*Rule:* Analyze file. "This is a cartoon, 1080p looks good at 2 Mbps". "This is Matrix, needs 8 Mbps".
**Pros:** 20-30% bandwidth saving. Better quality.
**Cons:** High compute to analyze complexity.

## 3. Protocol: HLS vs MPEG-DASH

### Option A: HLS (Apple)
**Pros:** Mandatory for iOS. Huge ecosystem.
**Cons:** Historically TS files (less efficient), high latency.

### Option B: MPEG-DASH
**Pros:** Codec agnostic. ISO standard.
**Cons:** Not natively supported on Safari (needs MSE).

### Verdict: Support Both (CMAF)
Use **CMAF** (Common Media Application Format).
- **Single Segment Format:** `.m4s` (Fragmented MP4).
- **Two Manifests:** `.m3u8` (HLS) points to `.m4s`. `.mpd` (DASH) points to same `.m4s`.
- **Result:** Storage efficiency (Store chunks once, serve both clients).

## 4. Encryption: CENC vs CTR vs CBC

### Problem
DRM fragmentation. Apple wants AES-CBC. Google wants AES-CTR.
**Option A:** Store 2 copies of every video. (Expensive!)
**Option B:** CENC (Common Encryption).
*Verdict:* Use CENC with CTR/CBC subsample encryption logic supported by CMAF to minimize storage.

## 5. Metadata: SQL vs NoSQL

### Decision: Hybrid
- **Catalog (Movies):** SQL (Postgres). Structured, relational (Actor -> Movie), low write volume.
- **History (Logs):** NoSQL (Cassandra). Write-heavy, time-series data.

## Output Checklist

✔ **CDN:** Build (Open Connect) tradeoff justified  
✔ **Encoding:** Per-Title efficiency detailed  
✔ **Format:** CMAF (One chunk, two manifests) strategy  
✔ **Storage:** SQL for Catalog, NoSQL for History
