# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Booking.com-like Service

## Performance Requirements

### Latency
- **Search:** < 500ms (Complex geospatial + date query).
- **Booking Flow:** < 2s (Transaction + locking).
- **Inventory Update:** < 1s (Propagate across regions).

### Throughput
- **Search QPS:** High (Look-to-Book ratio is 1000:1).
- **Booking TPS:** Low avg, High bursts (New Year's Eve bookings).

## Scalability

### Database
- **Hot Data:** Active bookings (Future + Past 30 days).
- **Cold Data:** Historical logs (7 years).
- **Partitioning:** Shard by `HotelID`. (All rooms for a hotel live on one shard).

## Availability

### Uptime
- **Target:** 99.99%.
- **Degradation:** If Booking Engine is down, Search should still work (Read Only).

## Reliability

### Data Integrity
- **No Double Booking:** ACID transactions are mandatory.
- **Idempotency:** Payment retries must not create duplicate reservations.

## Consistency

### CAP Theorem
- **Booking:** **CP** (Consistency over Availability). Cannot sell a room we don't have.
- **Search:** **AP** (Availability over Consistency). Okay to show a room that was *just* booked 100ms ago. "Optimistic Search".

## Efficiency

### Caching
- **Search Results:** Cache "Paris Search" for 5 mins? Complex due to pricing changes.
- **Inventory:** Cache availability bitmasks.

## Security

### PII (Personally Identifiable Information)
- **GDPR:** Passport numbers/Names must be encrypted and purgeable.
- **PCI:** Credit card tokenization.

## Output Checklist

✔ **CAP:** CP for Booking vs AP for Search distinction  
✔ **Sharding:** Partition by HotelID logic  
✔ **Latency:** Strict Search latency despite complex queries  
✔ **Integrity:** Zero tolerance for double-booking
