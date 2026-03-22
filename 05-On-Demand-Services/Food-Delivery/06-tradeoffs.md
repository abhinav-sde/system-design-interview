# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Food Delivery

## 1. Menu Storage: SQL (Relational) vs NoSQL (Document)

### Option A: SQL (Tables for Sections, Items, Mods)
**Pros:** Data integrity.
**Cons:** Many Joins to render one menu (`SELECT * FROM items JOIN modifiers ...`). Slow read. Rigid schema (Hard to support "Half-pizza toppings").

### Option B: NoSQL / JSON (Chosen)
**Pros:** Store Menu as 1 Document. Single Read. Flexible Schema.
**Cons:** Data duplication (Same modifier used in 10 items).
**Verdict:** Read speed > Write space. Use NoSQL + Cache.

## 2. Dispatch Timing: Immediate vs Delayed

### Option A: Immediate Dispatch (Like Uber)
*Mechanism:* User orders -> Call Driver.
**Pros:** Simple.
**Cons:** **Driver Wait Time**. If Prep takes 20 mins, Driver waits 15 mins unpaid. Drivers quit.

### Option B: Just-in-Time Dispatch (Chosen)
*Mechanism:* Estimate Prep Time (AI/Historical). Dispatch Driver at `PrepTime - TravelTime`.
**Pros:** Driver arrives exactly when food is ready. High efficiency.
**Cons:** Risk of food getting cold if no driver found.
*Mitigation:* Add buffer (dispatch 5 mins early).

## 3. Marketplace Model: 3-Party vs 1-Party

### Option A: 1-Party (Dominos)
Restaurant owns the fleet.
**Pros:** Quality control.
**Cons:** Inefficient (Driver sits idle between orders).

### Option B: 3-Party (DoorDash) - (Chosen)
Gig economy fleet.
**Pros:** Utilization. (Driver delivers Pizza, then Burger). Scale.
**Cons:** Consistency. Driver doesn't know restaurant procedure.

## 4. Search: Geo-Filter vs Global

### Option A: Global Search
Index all 500k restaurants.
**Pros:** Easy.
**Cons:** Search "Pizza" returns result in Italy. Useless.

### Option B: Geo-Shard (Chosen)
Create indices per City / S2 Cell.
**Pros:** Fast. Relevant.
**Cons:** Edge cases (User on border of two cells).

## 5. Payment: Auth & Capture

### Strategy
1. **Auth** (Hold) money when User places order.
2. **Capture** (Charge) money *only* when Restaurant confirms.
**Tradeoff:** 
- If we Capture early -> refund fees if Restaurant cancels.
- If we Capture late -> Risk of insufficient funds (rare).
- **Verdict:** Auth/Capture separation is standard logic.

## Output Checklist

✔ **DB:** NoSQL justification for Menus  
✔ **Logistics:** Just-in-Time dispatch tradeoff (Efficiency vs Cold Food)  
✔ **Search:** Geo-restricted index necessity  
✔ **Payments:** Auth/Capture flow for 3-party reliability
