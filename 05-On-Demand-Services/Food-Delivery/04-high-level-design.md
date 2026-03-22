# Step 4 → High Level Design (HLD)

## Goal
System architecture for Food Delivery

## Architecture Diagram

```
       ┌─────────────┐       ┌─────────────┐       ┌─────────────┐
       │   User App  │       │ Restaurant  │       │  Dasher App │
       └──────▲──────┘       │  Dimensions │       └──────▲──────┘
              │              └──────▲──────┘              │
              │ HTTP                │ HTTP                │ WebSocket
              ▼                     ▼                     ▼
       ┌─────────────────────────────────────────────────────────┐
       │                      API Gateway                        │
       └─────┬──────────────────────┬──────────────────────┬─────┘
             │                      │                      │
       ┌─────▼──────┐        ┌──────▼──────┐        ┌──────▼─────┐
       │Order Svc   │        │Menu Svc     │        │Dispatch Svc│
       │(Checkout)  │        │(Catalog)    │        │(Logistics) │
       └─────┬──────┘        └──────┬──────┘        └──────┬─────┘
             │                      │                      │
       ┌─────▼──────┐        ┌──────▼──────┐        ┌──────▼─────┐
       │Order DB    │        │Menu Cache   │        │Redis Geo   │
       │(NoSQL/SQL) │        │(Redis)      │        │+ VRP Engine│
       └─────┬──────┘        └──────┬──────┘        └────────────┘
             │                      │
             │                 ┌────▼──────┐
             │                 │Menu DB    │
             │                 │(NoSQL)    │
             │                 └───────────┘
             ▼
      ┌─────────────┐
      │Payment Svc  │
      └─────────────┘
```

## Component Breakdown

### 1. Menu Service (Read Heavy)
- **Structure:** Hierarchical (Rest -> Menu -> Section -> Item -> Modifier).
- **Cache:** Aggressive. RESTAURANT_123_MENU stored as bloated JSON.
- **Search:** Elasticsearch for "Thai food near me".

### 2. Order Service (State Orchestrator)
- **State Machine:** PLACED -> CONFIRMED -> PREPARING -> PICKUP_READY -> ON_WAY -> DELIVERED.
- **Timers:** If Restaurant doesn't confirm in 5 mins -> Auto-call or Cancel.

### 3. Dispatch Service (The Brain)
- **Input:** New Order + Estimated Prep Time.
- **Pool:** Available Dashers in Geohash.
- **Logic:** "Find driver who can arrive at Restaurant X at T+15mins".
- **Batching:** "Driver A represents lowest cost because they are already at Restaurant X picking up Order B".

### 4. Restaurant App (Integration)
- **Tablet:** Polling or WebSocket for "New Order".
- **POS Integration:** For big chains (McDonalds), direct integration to their kitchen system (No tablet).

## Data Flows

### Flow: Order Lifecycle
1. User Checkout.
2. **Order Svc** creates order (Status: CREATED).
3. **Payment Svc** holds funds.
4. **Order Svc** pushes to **Restaurant Tablet**.
5. Restaurant clicks "Confirm - 20 mins".
6. **Order Svc** updates Status: PREPARING.
7. **Order Svc** notifies **Dispatch Svc**: "Need driver at loc X in 15 mins".
8. **Dispatch Svc** waits (Delayed Job).
9. T-15 mins: **Dispatch Svc** selects Driver.
10. Driver Accepts.

## High Availability
- **Menu Fallback:** If Cache fails, hit DB (slow but works).
- **Dispatch Fallback:** If AI Dispatch fails, switch to "Greedy" mode (Just pick closest driver).

## Output Checklist

✔ **Architecture:** 3-App ecosystem (User/Rest/Driver)  
✔ **Menu:** Cached JSON blob strategy  
✔ **Order:** State Machine orchestration  
✔ **Dispatch:** Delayed dispatch logic based on Prep Time
