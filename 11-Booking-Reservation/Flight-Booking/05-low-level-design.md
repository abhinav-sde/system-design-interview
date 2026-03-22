# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Routing and Seat Maps

## 1. Route Finding (Graph)

**Nodes:** Airports. **Edges:** Flights.
**Problem:** Find all paths A -> B with < 3 stops within Time Window.

**Algorithm:**
- **BFS:** Good for shortest hops.
- **Optimization:** Filter edges by "Next 24 hours".
- **Pruning:** If layover < 45 mins (Min connection time), prune path.

**Caching:**
- Pre-calculate "Schedule" cache.
- `Key: NYC_LHR_Date`. `Value: List<Routes>`.
- Re-compute pricing dynamically, but Cache the Routes.

## 2. Seat Map & Overbooking

**Schema:**
```sql
TABLE flight_seats (
  flight_id UUID,
  seat_number VARCHAR(3), -- '12A'
  status INT, -- 0=Free, 1=Held, 2=Sold
  booking_class VARCHAR(1) -- 'Y'
);

TABLE flight_capacity (
  flight_id UUID,
  total_economy_seats INT, -- 150
  sold_economy_seats INT, -- 155 (Overbooked)
  authorized_capacity INT -- 160 (Max allowed)
);
```

**Logic:**
- Availability Check: `sold_economy_seats < authorized_capacity`.
- Seat Selection: `status == 0` for specific seat.
- *Note:* You can book a flight without a Seat Assignment (GTY - Guarantee).

## 3. PNR Generation (Short ID)

**Requirement:** 6-Character Alphanumeric (A-Z, 0-9).
- Total Space: $36^6 \approx 2 Billion$.
- **Collision:** Likely after a few years.
- **Re-use:** Archives PNRs after flight completion. Re-uses codes after 1 year.
- **Generation:** Custom pre-generated pool or Base36 encoding of Database ID (shifted).

## 4. Concurrent Locking (Redis)

**Scenario:** 2 users grab Seat 12A.
**Mechanism:**
- `SET seat:flight101:12A "user_session_id" NX EX 600` (Redis Set if Not Exists, 10 min expiry).
- If Success: Return "Held".
- If Fail: "Seat Taken".

## Output Checklist

✔ **Graph Algo:** Pruning logic for minimum connection times  
✔ **Schema:** Overbooking capacity fields vs Physical seats  
✔ **ID Gen:** PNR collision handling and re-use  
✔ **Locking:** Redis NX for temporary Seat Hold
