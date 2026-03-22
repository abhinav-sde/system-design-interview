# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Last-Mile Package Delivery Service (like Amazon Flex, Dunzo, Doorman)

## Core Use Cases

### Sender (e.g., Warehouse/Retailer)
- **Manifest Upload:** Upload list of 50 packages for delivery today.
- **Label Gen:** Generate QR/Barcodes.

### Driver (Flex/Gig Worker)
- **Block Scheduling:** Reserve a 4-hour block.
- **Scanning:** Scan packages at pickup point.
- **Routing:** Optimal route to drop 50 packages.
- **Proof:** Photo on doorstep.

### Recipient
- **Track:** Real-time map (Where is my package?).
- **Notifications:** "Next Stop" / "Delivered".

## Core Features (MVP)

✅ Shift/Block Management  
✅ Route Optimization (TSP Solver)  
✅ Barcode Scanner Integration  
✅ Proof of Delivery (Photo/Signature)  
✅ Exception Handling (Gate locked, Dog)  

## Optional Features (Nice-to-Have)

⭐ Geo-fencing (Unlock smart locker)  
⭐ Customer-Driver Call masking  
⭐ Dynamic Rerouting (Traffic)  
⭐ Returns pickup  

## Scope Boundaries

### In Scope
- **Last Mile only:** "Distribution Center" -> "Doorstep".
- Gig economy drivers (Personal vehicles).
- Route planning for ~50 stops.

### Out of Scope
- Line Haul (Trucks crossing country).
- Warehouse Robotics.
- Freight forwarding.

## Example Clarification Questions

**Q1:** Volume?  
**A:** High density. 1 Driver does 40-50 stops in a 4-hour block. (Ride sharing = 10 trips/day. This is intense).

**Q2:** Optimization?  
**A:** Critical. Saving 1 min per stop = 50 mins saved per block.

**Q3:** Connectivity?  
**A:** Driver app must work Offline. (Basements, elevators, rural areas).

**Q4:** Sorting?  
**A:** Packages are pre-sorted into "Zones" at the station.

## User Workflows

### Workflow 1: Pickup (Station)
```
Driver arrives for 8 AM - 12 PM block.
App guides to "Lane 5".
Driver scans 40 bags.
App validates: "You have all 40 packages".
App calculates Order: "Load Package A last (First drop)".
```

### Workflow 2: Delivery Loop
```
App navigates to Stop 1.
Driver arrives -> Geo-fence detects arrival.
App shows: "Deliver Package A (Envelope)".
Driver Scans A -> Takes Photo -> Swipes "Finish".
App routes to Stop 2.
```

## Key Differences from Food/Rides
1.  **Density:** 50 stops vs 1 stop.
2.  **Routing:** Traveling Salesman Problem is the central engine. Rides/Food use simple point-to-point.
3.  **Offline:** Critical. You can't scan a package if API fails.

## Output Checklist

✔ **Last Mile Focus:** Station to Doorstep  
✔ **Density:** 50 stops/block identified  
✔ **Offline:** Offline-first architecture required  
✔ **Optimization:** TSP (Route Opt) is core
