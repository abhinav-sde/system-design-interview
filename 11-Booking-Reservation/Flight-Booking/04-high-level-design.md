# Step 4 → High Level Design (HLD)

## Goal
System architecture for Airline Host

## Architecture Diagram

```
       ┌───────────────┐
       │ User / OTA    │
       └───────▲───────┘
               │
      ┌────────▼─────────┐
      │ API Gateway      │
      └────────┬─────────┘
               │
      ┌────────┴─────────────────────────┐
      ▼                                  ▼
┌──────────────┐                 ┌────────────────┐
│ Search Svc   │                 │ Booking Svc    │
│ (Route Svc)  │                 │ (PNR Engine)   │
└─────┬────────┘                 └───────┬────────┘
      │                                  │
┌─────▼────────┐                 ┌───────▼────────┐
│ Graph Engine │                 │ Booking DB     │
│ (In-Memory)  │                 │ (SQL)          │
└──────────────┘                 └───────┬────────┘
                                         │
                                 ┌───────▼────────┐
                                 │ Inventory DB   │
                                 │ (Seat Map)     │
                                 └────────────────┘
```

## Component Breakdown

### 1. Search Service (The Brain)
- **Role:** Finds routes.
- **Logic:** `BFS` or `A*` Algorithm.
- **Optimization:** Pre-compute common routes (NYC -> LHR).
- **Pricing:** Calls "Fare Engine" to attach price to route.

### 2. Booking Service (The Record Keeper)
- **Role:** Creates PNR.
- **PNR:** Unqiue 6-char alphanum string (`R7X9J2`).
- **Logic:** Validates inventory, processes pay, issues Ticket.

### 3. Inventory DB
- **Role:** Tracks Seats.
- **Schema:** `Flight_Date` -> `[Seat_1A: Free, Seat_1B: Sold, ...]`.

### 4. Fare Engine (Complex)
- **Role:** Determines Price.
- **Input:** Route + Passenger + Date + BookingClass (Y/J/F).
- **Output:** $500.

## Data Flows

### Flow: Search
1. User: NYC -> BOM.
2. Search Svc: Graph Search.
   - NYC -> LHR -> BOM (Delta + Virgin).
   - NYC -> DXB -> BOM (Delta + Emirates - Interline).
3. Search Svc: Calls Fare Engine for valid routes.
4. Returns: List of Itineraries.

### Flow: Booking
1. User picks Itinerary.
2. Booking Svc creates PNR `PENDING`.
3. Inventory Svc locks seats.
4. Payment Svc charges card.
5. Inventory Svc commits seats.
6. Ticket Svc issues E-Ticket number (13 digits).
7. PNR status `CONFIRMED`.

## Output Checklist

✔ **Architecture:** Graph Engine for Search vs SQL for Booking  
✔ **Concepts:** PNR vs Ticket distinction  
✔ **Complexity:** Fare Engine role  
✔ **Interline:** Handling multi-airline routes
