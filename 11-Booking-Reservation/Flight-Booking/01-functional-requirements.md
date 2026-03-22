# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for an Airline Booking System (like Skyscanner, Expedia, or an Airline Direct site)

## Core Use Cases

### Traveler Facing
- **Search:** One-way, Round-trip, Multi-city.
- **Filter:** Non-stop, Price, Airline, Time.
- **Seat Selection:** Visual map.
- **Book:** Payment and Ticketing (PNR Generation).

### System Facing
- **GDS Integration:** Global Distribution System (Amadeus, Sabre) connectivity.
- **Dynamic Pricing:** Fares change based on demand/time.
- **Inventory:** 200 seats per flight.

## Core Features (MVP)

✅ Flight Search Engine (Route connectivity)  
✅ GDS/Airline Gateway  
✅ Booking Engine (PNR Creation)  
✅ Seat Map & Selection  
✅ Check-in System  

## Optional Features (Nice-to-Have)

⭐ Frequent Flyer Integration  
⭐ Meal Selection  
⭐ Baggage Upsell  
⭐ Price Alerts  

## Scope Boundaries

### In Scope
- The Search Aggregator logic (Skyscanner model) OR The Airline Host (Delta model). We will design as an **Airline Host System** since Aggregation is just "Calling APIs".
- Managing own inventory.

### Out of Scope
- Crew Scheduling.
- Airport Operations (Gate management).

## Example Clarification Questions

**Q1:** Latency?  
**A:** Search is complex (Graph traversal). < 2s is acceptable.

**Q2:** Overbooking?  
**A:** **Yes**. Airlines intentionally sell 110% of seats expecting no-shows. System must support this config.

**Q3:** Consistency?  
**A:** **Strong**. Seat 1A cannot be sold to two people.

**Q4:** Scale?  
**A:** Major Airline: 5000 flights/day. 1M bookings/day.

## User Workflows

### Workflow 1: Search (Graph Problem)
```
User: NYC -> LHR.
System: Direct? NYC->LHR.
System: Connecting? NYC->CDG->LHR? NYC->AMS->LHR?
Return options sorted by Price.
```

### Workflow 2: Booking
```
User picks Flight 101.
User picks Seat 12F.
System Temporarily holds 12F.
User pays.
System generates PNR (Passenger Name Record).
System issues Ticket number.
```

## Key Challenges specific to Flights
1.  **Routing:** Finding paths between cities (Graph BFS).
2.  **Legacy Systems:** Interfacing with Mainframes/GDS (EDIFACT messages).
3.  **Complex Pricing:** Fare Classes (Economy Y, Economy B, Economy M) have different rules and prices for same seat.

## Output Checklist

✔ **Graph:** Search as a routing problem  
✔ **Legacy:** GDS/PNR terminology  
✔ **Business:** Overbooking logic necessity  
✔ **Complexity:** Fare Class structure
