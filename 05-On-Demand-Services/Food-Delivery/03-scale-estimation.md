# Step 3 → Estimate Scale

## Goal
Estimate capacity for Food Delivery Platform

## Traffic Estimation (Orders)

### Daily Volume
- **Users:** 20 Million active.
- **Frequency:** 1 order/week avg.
- **Daily Orders:** ~3 Million.
- **Peak Hour (Dinner):** 50% of orders occur in 2 hours.
- **Peak QPS:** (1.5M orders / 7200s) ≈ **200 Order QPS**.
- *Insight:* Order Write QPS is low. The load is on *viewing* menus and *tracking* (Read).

## Storage Estimation (The Menu)

### Menu Data
- **Restaurants:** 500,000.
- **Menu Size:** 50KB JSON (Items + Photos + Prices).
- **Total:** 500k * 50KB = **25 GB**.
- *Insight:* The entire active menu catalog fits in RAM. Redis is perfect for Menu Cache.

## State Management (Active Orders)

### Active Orders
- At peak dinner, maybe 500,000 active orders.
- Each order has state, driver loc, user polling.
- **Updates:** Driver location updates for 500k active orders = 160k QPS (3s interval). This is the heavy write load.

## Compute Infrastructure

### Dispatch Engine
- Must solve **Vehicle Routing Problem (VRP)**.
- Input: 1000 orders, 500 drivers (in a neighborhood).
- Complexity: $O(N^2)$ or higher.
- Requires dedicated Compute clusters running heuristic algorithms (Greedy / Simulated Annealing).

## Bandwidth

### Images
- High bandwidth for Food Photos (CDN).
- 500k Restaurants * 10 Photos * 100KB = 500 GB asset library. Trivial.

## Output Checklist

✔ **Order QPS:** Low (~200) write load  
✔ **Tracking QPS:** High (160k) location update load  
✔ **Menu Storage:** Tiny (25GB) - fits in RAM  
✔ **Compute:** Dispatch VRP complexity identified
