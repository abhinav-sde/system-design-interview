# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Ride Sharing

## 1. Location Storage: Database vs Memory

### Option A: Write to Postgres/Mongo
**Pros:** Durable. Easy query.
**Cons:** 330k writes/sec is very expensive (IOPS). Drives run hot.
**Reality:** 99% of location points are useless 10 seconds later.

### Option B: In-Memory (Redis) - (Chosen)
**Pros:** Extremely fast (sub-ms). Handles high throughput.
**Cons:** Data loss if crash.
**Mitigation:** Redis Replication + "It's okay to lose a 3s-old location".

## 2. Dispatching Strategy: Push vs Pull

### Option A: Driver Polls (`Find Rides`)
**Pros:** Simple HTTP.
**Cons:** High battery usage. Race condition (5 drivers click accept same millisecond).

### Option B: Server Push (Dispatcher Logic) - (Chosen)
**Mechanism:** Server chooses *one* driver (Best match) and sends offer.
**Pros:** No race condition. Better global optimization (Reduce ETA).
**Cons:** Complex logic.

## 3. Sharding: UserID vs Geo-Sharding

### Option A: Shard by UserID
**Pros:** Even distribution of data.
**Cons:** **Scatter-Gather**. To find "Drivers near Lat/Long", you must query ALL shards.

### Option B: Geo-Sharding (City-based) - (Chosen)
*Mechanism:* All SF data on Node A. All NYC data on Node B.
**Pros:** "Find nearby" is a local query on one node.
**Cons:** **Hotspots**. NYC node has 100x traffic of "Small Town" node.
**Fix:** Consistent Hashing with Virtual Nodes for big cities.

## 4. Map Matching: Raw vs Snap-to-Road

### Problem
GPS is noisy. Raw point might be "inside a building" or "on the wrong side of highway".

### Decision: Snap-to-Road HMM (Hidden Markov Model)
- **Lazy Snap:** Don't snap every point (expensive).
- **Route Snap:** Snap *trajectory* to street graph. important for ETA.
- **Tradeoff:** Latency vs Accuracy. Snap async for History, Snap standard for Live ETA.

## 5. Pricing: Pre-calc vs Just-in-Time

### Option A: Pre-calc (Surge Map)
Map is divided into hexes. Price updated every 5 mins.
**Pros:** Fast lookup.
**Cons:** Edge cases (I'm on boundary of high/low price).

### Option B: Real-time
Calculate supply/demand at exact moment of request.
**Pros:** Accurate.
**Cons:** Unpredictable. Hard to debug.
**Verdict:** Pre-calc Grid (Surge areas) is industry standard for transparency.

## Output Checklist

✔ **Sharding:** Geo-Sharding justified (Spatial locality)  
✔ **Storage:** In-memory volatility acceptance for locations  
✔ **Matching:** Push (Server logic) vs Pull  
✔ **Maps:** GPS Snap-to-Road tradeoff
