# Step 3 → Estimate Scale

## Goal
Estimate capacity for a Top Tier OTA (Online Travel Agent)

## Traffic Estimation

### Inventory
- **Hotels:** 1 Million.
- **Rooms/Hotel:** Avg 50.
- **Total Rooms:** 50 Million.
- **Availability Window:** 500 Days (1.5 years).
- **Total Inventory Records:** 50M Rooms * 500 Days = **25 Billion** availability slots.

### Throughput
- **Users:** 100 Million.
- **Search QPS:** 30,000 QPS.
- **Booking QPS:** 30 QPS (1000:1 ratio).
- **Peak Booking:** 300 QPS.
- *Insight:* The system is extremely Read-Heavy.

## Storage Estimation

### Availability Table
- **Row:** `(RoomID, Date, Status)` = 20 Bytes.
- **Total:** 25 Billion * 20 B = **500 GB**.
- **Fit:** Fits in RAM! (Redis Cluster). Or easily in Postgres.

### Bookings (History)
- **Bookings/Day:** 1 Million.
- **Size:** 1KB.
- **Daily:** 1 GB.
- **Yearly:** 365 GB.
- **Scale:** Trivial storage scale. Complexity is logic, not size.

## Search Index (Elasticsearch)

### Documents
- **Hotels:** 1M documents.
- **Updates:** Pricing/Availability updates.
- **Rate:** 500 updates/sec.
- *Challenge:* syncing SQL Inventory -> Elasticsearch quickly. If sync lags, users see "Available" but fail to book.

## Output Checklist

✔ **Look-to-Book:** 1000:1 ratio impact on design  
✔ **Inventory:** 25 Billion day-slots (Manageable)  
✔ **Search:** Sync latency challenge identified  
✔ **Scale:** 30k Search QPS vs 30 Booking QPS
