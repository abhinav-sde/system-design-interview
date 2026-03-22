# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Airline

## 1. Search: Pre-Computed vs Real-Time

### Option A: Real-Time Graph Search
**Pros:** Accurate.
**Cons:** Slow.
**Verdict:** **Hybrid**. Cache "Routes" (Schedules change rarely). Compute "Availability/Price" Real-time.

## 2. Overbooking: Risk vs Revenue

### Strategy
- Selling 100% seats = Safe but lower revenue (Empty seats from no-shows).
- Selling 110% seats = Higher revenue but risk of "Denied Boarding" compensation.
- **System decision:** ML model predicts "No Show Rate" per route. Monday Morning `LHR-JFK` has 2% no-show. Friday Night `LAS-LAX` has 10% no-show. Configures `authorized_capacity`.

## 3. Database: Relational vs Graph DB

### Option A: Graph DB (Neo4j)
**Pros:** Native routing queries.
**Cons:** Hard to scale writes/transactions for Bookings.
**Verdict:** **Polyglot**. Use Graph DB (or In-Memory Graph) for Search. Use SQL for PNR/Ticketing.

## 4. GDS: Direct Connect vs Distribution

### Option A: Sell only on own.com
**Pros:** Save GDS fees ($5/segment).
**Cons:** Lose visibility on Expedia/Kayak.
**Verdict:** Must support GDS standards (EDIFACT) to survive.

## Output Checklist

✔ **Business:** ML-driven Overbooking logic  
✔ **Database:** Polyglot persistence rationale  
✔ **Architecture:** Search/Booking Hybrid caching  
✔ **Distribution:** GDS cost/reach tradeoff
