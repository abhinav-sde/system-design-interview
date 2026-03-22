# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Ticketing

## 1. Locking: Database vs Redis

### Option A: DB Row Lock (`SELECT FOR UPDATE`)
**Pros:** ACID. Reliability.
**Cons:** 100k rows locked? Database dies. TPS limit ~2000.
**Verdict:** Too slow for Mega Events.

### Option B: Redis (`SETNX`) - (Chosen)
**Pros:** 100k ops/sec.
**Cons:** If Redis crashes, locks are lost (Free seats appear).
**Mitigation:** Redis Persistence (AOF) + Reconciliation script. Acceptable risk for speed.

## 2. Queue Logic: Random vs FIFO

### Option A: FIFO (First In First Out)
**Pros:** "Fair" to early birds.
**Cons:** Encourages DDOS at T-minus-1-second. Crash risk.

### Option B: Pre-Queue Randomization - (Chosen)
**Logic:** Waiting Room opens 30 mins early. At On-Sale time, existing users are Shuffled. New users go to back.
**Pros:** Removes "Speed" advantage. Discourages script kiddies overloading exactly at start time.

## 3. Seat Selection: Pick Your Seat vs Best Available

### Option A: Pick Your Seat (Interactive Map)
**Pros:** Better UX.
**Cons:** **Data Contention**. "This seat is already taken" error loop.
**Verdict:** Use for smaller venues / slow sales.

### Option B: Best Available (Auto-assign)
**Pros:** Max TPS. System just grabs next 2 bits.
**Cons:** User might hate the seats.
**Verdict:** Use for Mega Events (High demand).

## Output Checklist

✔ **Locking:** Redis speed justification over SQL safety  
✔ **Fairness:** Pre-Queue Randomization to mitigate DDOS  
✔ **UX vs Performance:** "Pick Seat" vs "Best Available" toggle based on demand  
✔ **Recovery:** AOF/Reconciliation for Redis failures
