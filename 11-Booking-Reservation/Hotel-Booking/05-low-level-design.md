# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Inventory Management and Concurrency

## 1. Inventory Database Schema

Stupid Approach: One row per booking. `Start: Aug 1, End: Aug 5`.
- Querying "Is Aug 3 free?" requires checking overlaps. $O(N)$. Slow.

**Optimized Approach: Daily Counters**
Table: `room_type_inventory`
```sql
hotel_id | room_type_id | date       | total_count | reserved_count
---------|--------------|------------|-------------|---------------
100      | DELUXE       | 2024-08-01 | 10          | 2
100      | DELUXE       | 2024-08-02 | 10          | 3
```

**Booking Query (Aug 1 - Aug 3):**
```sql
SELECT count(*) FROM room_type_inventory
WHERE hotel_id=100 AND room_type_id=DELUXE 
AND date IN ('2024-08-01', '2024-08-02')
AND (total_count - reserved_count) > 0
FOR UPDATE; -- Row Lock
```
If `count(*)` == 2 (Number of nights), then Proceed.

## 2. Concurrency Control

**Scenario:** 1 Room left. User A and User B click Book same second.
- **Pessimistic Locking (`FOR UPDATE`):**
  - DB locks rows for Aug 1, Aug 2.
  - User A gets lock. Succeeds.
  - User B waits, then fails ("Inventory changed").
  - **Pros:** Correct.
  - **Cons:** DB load.

**Optimistic Locking (Versioning):**
- Read count = 5.
- `UPDATE ... SET count=6 WHERE count=5`.
- If RowsUpdated == 0, Retry.
- **Verdict:** For high contention (Concerts), Pessimistic is better (User waits vs User fails loop). For Hotels (Low contention), Optimistic is fine.

## 3. Dealing with Abandoned Bookings

User books -> Locks Inventory -> Closes Tab.
**Solution: TTL (Time To Live)**
- Reservation Status: `TEMPORARY_HOLD`.
- Redis Key: `booking:123` -> Expiry 10 mins.
- **Audit Job:** Every minute, query `SELECT * FROM bookings WHERE status='HOLD' AND created_at < NOW() - 10m`.
- Action: Release Inventory, Cancel Booking.

## 4. Search Availability Indexing

**Problem:** ES doesn't support joins well.
**Document Structure:**
```json
{
  "hotel_id": 100,
  "nested_availability": [
    { "date": "2024-08-01", "rooms": 8 },
    { "date": "2024-08-02", "rooms": 7 }
  ]
}
```
**Query:** Use `nested` query to ensure ALL dates in range meet criteria.

## Output Checklist

✔ **Schema:** Daily Counter model optimization (O(1) lookup vs O(N) overlap)  
✔ **Concurrency:** Pessimistic vs Optimistic locking tradeoff  
✔ **Lifecycle:** Handling Abandoned Bookings via TTL/Reaper  
✔ **Search:** Nested document structure for Availability in ES
