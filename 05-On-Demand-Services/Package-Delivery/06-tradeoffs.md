# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Logistics

## 1. Route Calculation: Pre-Computed vs Dynamic

### Option A: Fully Dynamic (Ride-Share style)
*Mechanism:* Assign stop anytime.
**Pros:** Flexible. Handle "Same Day" orders inserted mid-day.
**Cons:** **Sub-optimal**. Driver ends up zig-zagging. Logistics efficiency drops.

### Option B: Pre-Computed Blocks (Chosen)
*Mechanism:* Freeze manifest at 2 AM. Compute global optimum.
**Pros:** Maximum density (high efficiency). Predictable driver shift.
**Cons:** Rigid. Can't easy handle status changes.

## 2. Driver Network: Crowdsourced (Flex) vs Professional (UPS)

### Option A: Professional (Vans)
**Pros:** Capacity (400 pkgs/truck). Reliability.
**Cons:** High fixed cost. Hard to scale for Christmas peak.

### Option B: Crowdsourced Cars (Chosen)
**Pros:** Elastic. Infinite scaling (just hire more gig workers).
**Cons:** Low capacity (40 pkgs/sedan). Variability.
**Implication:** System must cater to "Amateur" drivers (Better UI, turn-by-turn limits).

## 3. Order Assignment: Random vs Clustering

### Option A: Random/FCFS
**Result:** Drivers cross paths constantly. Inefficient.

### Option B: Geographical Clustering (Chosen)
*Mechanism:* Divide city into zones. "Driver A owns Zone 1".
**Pros:** Search density. Driver learns the neighborhood (Gate codes etc).
**Cons:** Load Balancing. Zone 1 might be heavy, Zone 2 empty.
**Fix:** Dynamic re-balancing of zone borders nightly.

## 4. Scan Validation: Cloud vs Local

### Option A: Cloud Verify
*Mechanism:* Scan -> API Call -> Beep.
**Pros:** Source of Truth.
**Cons:** Latency. 500ms delay x 50 packages = Frustration. Fail if offline.

### Option B: Local Verify (Chosen)
*Mechanism:* Download manifest. Scan -> Local DB Check -> Beep.
**Pros:** Instant. Works offline.
**Cons:** Data might be stale (Pkg cancelled 1 min ago).
**Verdict:** UX speed wins. Stale data is handled as edge case.

## Output Checklist

✔ **Routing:** Pre-computed efficiency justified  
✔ **Network:** Gig-economy implications on software design  
✔ **Clustering:** Geo-zones for density  
✔ **Offline:** Local validation tradeoff justified
