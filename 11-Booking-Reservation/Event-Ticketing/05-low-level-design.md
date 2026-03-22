# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Virtual Queue and Seat Maps

## 1. Virtual Waiting Room (Net-Wait)

**Architecture:**
- **State:** Stored in Redis. `Queue:EventID -> List<UserID>`.
- **Token:** JWT (Signed). Contains `exp`, `event_id`, `position`.
- **Client Polling:** Client asks `GET /queue/status`. Server says `Pos: 500`.
- **Burst Handling:** If 1M users hit `/queue/status`, we die.
- **Optimization:** Use **Edge Computing**. Cloudflare Workers hold the queue logic. Only allowed traffic hits Origin.

## 2. Seat Map Data Structure (Bitmasks)

Storing 100k seats as JSON objects is bloat.
**Bitmap:**
- 1 = Available, 0 = Taken.
- 100,000 bits = 12.5 KB.
- **Chunking:** Divide stadium into Sectors.
  - Sector A: 1000 bits.
- **Client Side:** Client downloads "Stadium SVG" (Static). Client downloads "Sector A Status" (Binary). Client overlays Red/Green dots based on bits.

## 3. Distributed Locking (Redis scripts)

Problem: "Best Available" search.
- User wants "2 adjacent seats".
- Naive: Loop through all seats? Slow.

**Geospatial Logic/Graph:**
- Map seats to 1D array.
- "Adjacent" = `Index` and `Index+1` are free.
- **Lua Script in Redis:**
  ```lua
  -- Find 2 consecutive bits set to 1
  -- Atomically set them to 0
  -- Return Index
  ```
- **Atomicity:** Lua script executes atomically. No race condition.

## 4. Bot Prevention

- **Rate Limit:** 1 session per Browser Fingerprint.
- **Challenge:** PoW (Proof of Work) JS Puzzle before entering queue.
- **After Sale:** Audit log analysis. If 1 Credit Card buys 500 tickets across 100 accounts, cancel them.

## Output Checklist

✔ **Queue:** Edge/Cloudflare Worker implementation for 1M concurrents  
✔ **Map:** Bitmap usage for bandwidth efficiency  
✔ **Allocation:** Lua Script for atomic "Find & Lock" of adjacent seats  
✔ **Security:** PoW and Rate Limiting
