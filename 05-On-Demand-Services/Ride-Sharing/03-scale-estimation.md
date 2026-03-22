# Step 3 → Estimate Scale

## Goal
Estimate capacity for Uber (Global)

## Traffic Estimation (Location Updates)

### Drivers
- **Total Drivers:** 5 Million.
- **Active Concurrent:** 1 Million.
- **Update Frequency:** Every 3 seconds.
- **Write QPS:** 1M / 3 = **333,000 QPS**.
- **Payload:** ID + Lat + Long + Heading = ~100 Bytes.
- **Ingress:** 333k * 100B = 33 MB/s (Low bandwidth, high IOPS).

## Traffic Estimation (Rides)

### Trips
- **Daily Rides:** 20 Million rides/day.
- **Requests:** Assume 2x requests (some cancelled/no driver found).
- **Request QPS:** 40M / 86400 ≈ **460 QPS**. (Surprisingly low compared to location updates).
- *Insight:* The difficulty is NOT handling path booking requests, it's handling the background location stream.

## Storage Estimation

### Ephemeral (Redis)
- **Active Drivers:** 1 Million.
- **Record:** `DriverID -> {Lat, Long, Status}`.
- **Size:** 1M * 200B = **200 MB**.
- *Insight:* The entire state of world's active drivers fits in RAM of a single Raspberry Pi. The challenge is the *update rate*.

### Archival (Cassandra/S3)
- **Location History:** Store points for safety/disputes.
- **Volume:** 333k records/sec.
- **Daily Size:** 333k * 100B * 86400 ≈ **2.8 TB/day**.
- **Retention:** Keep for 1 year -> 1 PB.

## Compute Infrastructure

### Geo Service
- Needs high single-threaded performance for Geo-hashing?
- No, use Redis Geo (Requests per second per core are high).
- **Cluster:** 10-20 Redis nodes sharded by City.

### Dispatch Service
- Matching logic (find 10 nearest, filter by capacity).
- CPU intensive.
- Auto-scale based on Request QPS.

## Output Checklist

✔ **Write Load:** 333k QPS location updates (High)  
✔ **Read Load:** Booking QPS is low (~500 QPS)  
✔ **Storage:** RAM requirement is tiny (200MB), Disk is high (PB)  
✔ **Bottleneck:** Database IOPS, not Bandwidth
