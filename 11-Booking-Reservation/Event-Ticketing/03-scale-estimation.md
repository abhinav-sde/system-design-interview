# Step 3 → Estimate Scale

## Goal
Estimate capacity for a Mega Event

## Scenario: Stadium Concert

### Inventory
- **Seats:** 100,000.
- **State:** Each seat has state (Free, Held, Sold).
- **Seat Map Size:** 100k seats * 2 bits = 25KB (Bitmask). Tiny!

### Traffic (The Surge)
- **Interested Users:** 5 Million.
- **Arrival Window:** 10 minutes (9:50 - 10:00).
- **Peak QPS:** 5M / 600s = 8,300 QPS (Sustainable).
- **Instant Spike:** 1M requests at 10:00:01.
- **Booking Rate:** 5M users fighting for 100k seats.
- **Sell Out Time:** If TPS = 500, Time = 100k / 500 = 200 seconds (3 mins).

## Storage Estimation

### Event Data
- **Events/Year:** 10,000.
- **Storage:** Minimal.

### Transaction Logs
- **High Value:** Each row is worth $100-$1000.
- **Durability:** Logs must be replicated to 3 zones.

## Bandwidth (Seat Map Streaming)
- **Update push:** If 10,000 people are viewing the map, and 100 seats sell per second.
- **Payload:** Disseminating updates is heavy.
- **Optimization:** Users don't need real-time updates of *other* sections. Only update sector they are viewing.

## Output Checklist

✔ **Spike:** The "Instant Spike" vs "Window" traffic profile  
✔ **Payload:** Seat Map Bitmask efficiency (25KB)  
✔ **Sell-out:** Calculation of Time-to-Sold-Out at max TPS  
✔ **Bandwidth:** Fan-out updates challenge
