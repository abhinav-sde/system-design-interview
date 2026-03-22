# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Airline System

## Performance Requirements

### Latency
- **Search:** < 1-2s. (Graph traversal takes time).
- **Seat Map Load:** < 500ms.
- **Booking:** < 5s (Interacting with Payment + GDS).

### Throughput
- **Search:** Very High (Bots/Scrapers hammer Airlines).
- **Booking:** Moderate.

## Scalability

### Database
- **Reads:** Massive.
- **Writes:** Low.
- **Caching:** Crucial for Fares/Routes.

## Availability

### Uptime
- **Target:** 99.99%.
- **Impact:** If system is down, planes fly empty. Revenue loss is instant.

## Reliability

### Data Integrity
- **PNR:** The PNR is the source of truth. Must be durable (Multi-region replication).
- **History:** 10 years of flight history (Legal requirement).

## Consistency

### Inventory
- **Strict:** Double booking specific seats (12A) is bad. Double booking the *flight* (Overbooking economy) is Business Logic, not an error.

## Efficiency

### Cost
- **GDS Lookups:** Every query to Amadeus costs money ($0.001).
- **Cache:** Maximize "Look to Book" without hitting GDS.

## Security

### Compliance
- **DHS:** Must send Passenger Manifest to Govt (TSA/Border Control).
- **PCI:** Credit card handling.

## Output Checklist

✔ **Cost:** GDS Query costs impact on Caching strategy  
✔ **Integrity:** PNR durability requirement  
✔ **Latency:** Higher budget (2s) for complex route search  
✔ **Security:** Government regulation compliance
