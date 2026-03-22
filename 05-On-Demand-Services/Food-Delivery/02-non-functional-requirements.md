# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for DoorDash-like Service

## Performance Requirements

### Latency
- **Menu Load:** < 200ms (Heavily cached).
- **Order State Update:** < 1s (Restaurant -> User).
- **Search:** Geo-restricted search must be fast.

### Throughput
- **Order Volume:** Spiky. Lunch (11-1) and Dinner (6-8). 10x normal load.
- **Menu Updates:** Low.

## Scalability

### Geographic Density
- Food delivery is **Hyper-Local**.
- Sharding by S2 Cell / Geohash is perfect. A user in NY never orders from SF.

### Catalog
- 500k Restaurants.
- Standard Restaurant = 100 items. complex modifiers.
- Total Items: 50 Million (Small catalog compared to Amazon).

## Availability

### Uptime
- **Target:** 99.99%.
- **Resilience:** If Driver App crashes, Restaurants can still receive orders (Manual dispatch backup).

## Reliability

### Order Lifecycle
- **No Lost Orders:** "Hungry User" + "Lost Order" = Radius of fury.
- **Idempotency:** Payment charge must happen exactly once.

## Consistency

### Menu Availability
- **Eventual:** OK. But "Sold Out" should propagate fast (<1 min).
- **Order State:** Strong.

## Efficiency

### Logistics Optimization
- **Batching Efficiency:** Increasing orders/hour/driver by 10% = Massive profit.
- System must aggressively look for batched routes (Traveling Salesman Problem).

## Output Checklist

✔ **Hyper-Local:** Geo-sharding suitability  
✔ **Spikey Traffic:** Lunch/Dinner peaks identified  
✔ **Reliability:** Idempotency for payments  
✔ **Logistics:** Batching optimization as a core NFR
