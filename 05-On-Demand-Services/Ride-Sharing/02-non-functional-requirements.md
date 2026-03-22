# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Uber-like Service

## Performance Requirements

### Latency
- **Driver Location Update:** < 100ms (Must reflect to Rider quickly).
- **Matching:** < 2s (Find and offer to driver).
- **ETA Calculation:** < 200ms.

### Throughput
- **Location Ingest:** Massive write throughput (Heavy write-heavy system).
- **Read/Write Ratio:** 1:1 or even 1:5 (Writes > Reads). Drivers update location constantly even if no one is looking.

## Scalability

### Geographic Scale
- **Global:** Service operates in 400 cities.
- **Sharding:** Cannot shard by UserID. Must shard by **Location/City** (Geo-Sharding).

### Traffic Patterns
- **Commute Peaks:** 8 AM and 6 PM.
- **Events:** Concerts/Sports cause localized massive spikes (Surge).

## Availability

### Uptime
- **Target:** 99.99%.
- **Partition Tolerance:** If "New York" shard goes down, "London" must work fine.
- **Graceful Degradation:** If "Maps" is slow, ETA might be stale, but Booking must work.

## Reliability

### Data Loss
- **Trip Data:** Zero data loss (Financial/Safety).
- **Location Stream:** Ephemeral. Losing a few GPS points is acceptable (Driver will send another in 3s).

## Accuracy

### GPS Drift
- System must map-match raw GPS to road network.
- Handle "Tunnel" scenarios (Signal loss).

## Consistency

### Trip State
- **Strong Consistency:** Using FSM (State Machine).
- A Trip cannot be `STARTED` and `CANCELLED` at the same time.
- A Driver cannot be `AVAILABLE` and `ON_TRIP` at the same time.

## Efficiency

### Battery
- **Driver App:** Always on GPS + Screen + Data. Critical to optimize protocol (Binary/Protobuf over JSON).
- **Rider App:** Background location only when waiting.

## Output Checklist

✔ **Geo-sharding:** identified as necessary strategy  
✔ **Write-Heavy:** Unique traffic pattern (Writes > Reads)  
✔ **Consistency:** Strong consistency for Trip State Machine  
✔ **Reliability:** Ephemeral vs Durable data distinction
