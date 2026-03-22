# Step 3 → Estimate Scale

## Goal
Estimate capacity for a Major Airline (e.g., Delta)

## Inventory Estimation

### Flights
- **Daily Flights:** 5,000.
- **Days:** 330 days (Window).
- **Active Flights:** 1.6 Million.
- **Seats/Flight:** Avg 200.
- **Total Inventory:** ~300 Million seats available.

## Throughput Estimation

### Search
- **Users:** 10M DAU.
- **Queries:** 5 queries/user.
- **Bot Traffic:** 5x user traffic.
- **Total QPS:** 5,000 QPS.
- **Complexity:** Each query checks multiple days/routes.

### Booking
- **Volume:** 500,000 bookings/day.
- **TPS:** ~6 TPS. (Peak 60 TPS).
- *Insight:* Write volume is tiny.

## Graph Data
- **Airports:** ~10,000 relevant ones.
- **Routes:** Direct flights ~50,000 edges.
- **Graph Size:** Tiny. Can fit entirely in RAM (NetworkX / Neo4j in-memory).

## Storage

### PNR Data
- **Size:** 5KB / PNR (Pax details, Itinerary, SSRs).
- **Daily:** 0.5M * 5KB = 2.5 GB.
- **Yearly:** 1 TB.
- **Scale:** Small. Relational DB handles this easily.

## Output Checklist

✔ **Graph:** Network topology fits in RAM  
✔ **Traffic:** Heavy Read (Search) vs Low Write (Booking)  
✔ **Storage:** 1 TB/year is trivial  
✔ **Bots:** Impact of scraper traffic on capacity
