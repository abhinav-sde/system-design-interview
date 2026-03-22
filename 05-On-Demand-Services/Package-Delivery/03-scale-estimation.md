# Step 3 → Estimate Scale

## Goal
Estimate capacity for Logistics Platform

## Volume Estimation

### Packages
- **Daily Packages:** 10 Million.
- **Drivers:** 200,000 active/day.
- **Stops/Driver:** 50.
- **Scans:** Each package scanned ~4 times (Sort, Pickup, Delivery, Exceptions).
- **Scan Events:** 40M daily scans.

### Peak Traffic (Morning Wave)
- **Waves:** Drivers start at 8 AM, 10 AM, etc.
- **8 AM Wave:** 50,000 drivers start.
- **Simultaneous Scans:** 50k drivers * scanning 1 pkg/sec for 15 mins.
- **Ingest QPS:** 50,000 QPS (Scan validation).
- *Insight:* High burst load at start of shifts.

## Compute: Route Optimization

### The Heavy Lift
- **Input:** 10M packages -> Need to bundle into 200k optimized routes.
- **Constraint:** VRP (Vehicle Routing Problem) with Time Windows.
- **Compute:** 
  - Cannot do real-time.
  - **Overnight Job:** Run MapReduce/Spark job from 2 AM - 6 AM to build routes for 8 AM.
  - Requires massive cluster (thousands of cores).

## Storage

### Photos (High Volume)
- 10M deliveries * 1 Photo (2 MB).
- **Daily Storage:** 20 TB/day.
- **Cost:** Huge.
- **Optimization:** Compress heavily. Move to Glacier after 30 days.

### Tracking History
- GPS point every 5 seconds per driver.
- Similar scale to Ride-Sharing (but fewer drivers).

## Output Checklist

✔ **Scans:** 50k QPS burst at shift start  
✔ **Compute:** Overnight Batch VRP Optimization identified  
✔ **Storage:** 20TB/day photos (Massive object storage need)  
✔ **Structure:** Wave-based traffic pattern
