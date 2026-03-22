# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Booking

## 1. Database: SQL vs NoSQL

### Option A: NoSQL (Cassandra/Dynamo)
**Pros:** Scale.
**Cons:** **No ACID Transaction across rows**. Booking Aug 1-5 requires atomically updating 5 rows. DynamoDB supports Transactions now, but constraints apply.
**Verdict:** **SQL (Postgres)** is safer for Inventory. Easy strict consistency.

## 2. Search Freshness: Real-time vs Cached

### Option A: Check Availability in Search
**Pros:** No "Phantom" availability.
**Cons:** Destroys Database. (1M searches checking DB locks).
**Verdict:** **Cache/Index Search**. Search shows "Likely Available". Real check happens at "Book" click.
**Impact:** 1% of users might see "Room not available" after clicking. Acceptable Tradeoff.

## 3. Inventory Granularity: Hotel vs Room

### Option A: Specific Room (Room 101)
**Pros:** User picks view.
**Cons:** Fragmentation (Gap problem). Hard to optimize occupancy.

### Option B: Room Type (Deluxe King) - (Chosen)
**Pros:** Flexible. Can shuffle guests. "Run of House".
**Verdict:** Most hotels sell Types, not specific rooms (Except Airbnb).

## 4. Locking Strategy

### Option A: Database Lock
**Pros:** Simple. Reliable.
**Cons:** Connection limit.

### Option B: Redis Distributed Lock (`Redlock`)
**Pros:** Fast.
**Cons:** Complexity. If Redis crashes/drifts, double booking happens.
**Verdict:** **Database Lock**. Reliability > Speed for Bookings. Throughput isn't high enough to break Postgres.

## Output Checklist

✔ **Consistency:** SQL preference for strict Multi-Row ACID  
✔ **UX:** "Optimistic Search" tradeoff accepted  
✔ **Inventory:** Room Type abstraction benefits  
✔ **Locking:** DB Lock reliability over Redis speed
