# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Music Streaming

## 1. Delivery: P2P vs CDN

### Option A: Peer-to-Peer (Old Spotify)
*Mechanism:* Desktop clients upload cached songs to neighbors.
**Pros:** Bandwidth cost ~0.
**Cons:** Battery drain for users. Uplink saturation. Hard to implement on Mobile (NAT types).
**Fate:** Abandoned in 2014.

### Option B: CDN + Aggressive Caching (Chosen)
*Mechanism:* User downloads from CloudFront. Stores encrypted blob locally (Limit 1GB).
**Pros:** Reliable. Simple. Control.
**Cons:** Bandwidth cost (managed by caching).

## 2. API Style: REST vs GraphQL

### Option A: REST
**Pros:** Cacheable at HTTP layer.
**Cons:** Mobile app needs "Album Info + Artist Info + Top 5 Tracks". Requires 3 calls or custom endpoint.

### Option B: GraphQL (Chosen for Client)
**Pros:** Single round trip. Fetch exactly what UI needs.
**Cons:** Server complexity.
*Verdict:* Spotify uses "Hermes" (Internal protocol) but GraphQL is the modern equivalent for this problem.

## 3. Playlists: Array vs Linked List

### Option A: Linked List (`next_track_id`)
**Pros:** Easy to insert in middle.
**Cons:** Hard to "Jump to track 50". Send request is $O(N)$.

### Option B: Ordered Array / Map (`position: int`) - (Chosen)
**Pros:** Random access.
**Cons:** Inserting at pos 1 requires updating positions 2..1000.
*Optimization:* Use floating point positions/fractional indexing (`1.0`, `1.5`, `2.0`) to avoid rebalancing often.

## 4. Audio Quality vs Data

### Decision: Adaptive bitrate
- **WiFi:** 320 kbps (Extreme).
- **4G:** 160 kbps (High).
- **Poor:** 96 kbps (Normal).
- **Tradeoff:** Quality < Continuity. Music stopping is worse than slightly muddy artifacts.

## 5. Storage: SQL vs NoSQL for Metadata

### Option A: SQL (Postgres)
**Pros:** Joins (Artist -> Albums). ACID.
**Cons:** Scale. 100M Tracks is fine, but 4B playlists kill SQL.

### Option B: Hybrid (Chosen)
- **Static Catalog (Songs/Artists):** SQL (Read heavy, infrequent writes).
- **User Data (Playlists/History):** Cassandra/DynamoDB (Write heavy, massive scale).

## Output Checklist

✔ **Delivery:** Why P2P was abandoned for CDN  
✔ **Playlists:** Fractional indexing for reordering  
✔ **Data Model:** Hybrid SQL/NoSQL strategy  
✔ **Quality:** Adaptive bitrate strategy
