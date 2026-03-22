# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Ride Sharing Service (like Uber, Lyft, Grab)

## Core Use Cases

### Rider (Passenger)
- **Request Ride:** Input destination -> Get Fare Estimate -> Confirm.
- **Tracking:** See driver location in real-time.
- **History:** View past trips.

### Driver
- **Availability:** Go Online/Offline.
- **Acceptance:** Receive "Ride Offer" -> Accept/Reject within 15s.
- **Navigation:** Turn-by-turn directions.

### System Facing
- **Matching:** Find nearest available driver for a rider.
- **Pricing:** Dynamic Pricing (Surge) based on supply/demand.
- **Location:** Update driver GPS every 3 seconds.

## Core Features (MVP)

✅ Real-time Location Tracking (GeoHash/H3)  
✅ Matching Engine (Dispatch)  
✅ Pricing Service (Surge)  
✅ Trip Management (State Machine)  
✅ Payment Integration  

## Optional Features (Nice-to-Have)

⭐ Car Pooling (Uber Pool) - High complexity  
⭐ Scheduled Rides  
⭐ Multi-stop trips  
⭐ Driver Tipping / Ratings  
⭐ Fraud Detection (GPS spoofing)  

## Scope Boundaries

### In Scope
- Core flow: Request -> Match -> Trip -> Pay.
- Standard 1 Rider / 1 Driver scenario.
- Geospatial index implementation.

### Out of Scope
- Uber Eats/Food Delivery (Separate Category).
- Public Transit integration.
- Autonomous vehicle logic.

## Example Clarification Questions

**Q1:** Latency?  
**A:** Matching must happen < 2 seconds. Driver location lag < 5 seconds.

**Q2:** Scale?  
**A:** 100 Million MAU. 1 Million concurrent Drivers.

**Q3:** Consistency?  
**A:** Strong consistency for "Driver Assignment". A driver cannot be assigned to two riders.

**Q4:** Map Data?  
**A:** Assume we use a 3rd party (Google Maps) for Routing/ETA, but we handle the *Location Indexing* ourselves.

## User Workflows

### Workflow 1: Driver Updates Location
```
Driver App sends GPS (Lat, Long) every 3s via UDP/HTTP.
Location Service updates Redis Geo index.
History Service logs point for trip playback.
```

### Workflow 2: Rider Requests Ride
```
Rider selects "Home".
App calls Pricing Service -> Returns $15.
Rider confirms.
Dispatch Service searches Geo Index for drivers with status=AVAILABLE within 2km.
Sends "Offer" to Driver A.
Driver A accepts.
Trip Created.
```

## Key Challenges specific to Rides
1.  **High Frequency Writes:** 1M Drivers * 1 update/3s = 330k writes/sec to DB.
2.  **Geospatial Scale:** Efficiently querying "Points in Polygon" or "Nearest Neighbor" at high velocity.
3.  **Race Conditions:** Two riders requesting the same driver milliseconds apart.

## Output Checklist

✔ **Real-time:** GPS updates every 3s identified  
✔ **Matching:** Dispatch logic defined  
✔ **Consistency:** Strong requirement for assignment  
✔ **Writes:** 330k TPS location update load
