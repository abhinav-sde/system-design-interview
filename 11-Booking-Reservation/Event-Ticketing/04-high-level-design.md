# Step 4 → High Level Design (HLD)

## Goal
System architecture for Ticketmaster

## Architecture Diagram

```
       ┌───────────────┐
       │ User (1M+)    │
       └───────▲───────┘
               │
      ┌────────▼─────────┐
      │ CDN / WAF        │ ◄── Rate Limit / Bot Block
      └────────┬─────────┘
               │
      ┌────────▼─────────┐       ┌───────────────┐
      │ Virtual Queue    │──────►│ Queue Service │
      │ (Waiting Room)   │       │ (Redis)       │
      └────────┬─────────┘       └───────────────┘
               │ (Leaky Bucket)
      ┌────────▼─────────┐
      │ Booking API      │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐       ┌───────────────┐
      │ Seat/Lock Svc    │──────►│ Redis Cluster │
      │ (Inventory)      │       │ (Short Locks) │
      └────────┬─────────┘       └───────────────┘
               │
      ┌────────▼─────────┐
      │ Payment & SQL    │
      │ (Persistence)    │
      └──────────────────┘
```

## Component Breakdown

### 1. Virtual Queue (The Dam)
- **Role:** Protects backend.
- **Logic:** Issues `Tokens` to users.
- **Throughput:** Allows N users/sec to pass to Booking API based on System Health.

### 2. Booking API
- **Role:** Show Seat Map, Pick Seats.
- **Access:** Rejects requests without valid Queue Token.

### 3. Lock Service
- **Role:** Handles seat reservation.
- **DB:** Redis (Fastest).
- **Key:** `event:123:seat:A1`.

### 4. Persistence Svc
- **Role:** Finalize sale.
- **DB:** Postgres.
- **Action:** Move Seat Status: `Held` -> `Sold`.

## Data Flows

### Flow: The Queue
1. User 1..1M lands on `/event/taylor-swift`.
2. CDN serves "Waiting Room" HTML (Static).
3. Client WebSocket connects to **Queue Svc**. establishes position.
4. **Queue Svc** monitors Lock Service load. "Load is low".
5. Broadcasts: "Users 1-1000, Here is your Token".
6. User browser redirects to `/buy`.

### Flow: The Buy
1. User requests "Best Available 2 Seats".
2. **Lock Svc** checks Redis. Finds A1, A2.
3. `SET seat:A1 "User1" NX EX 300` (5 mins).
4. Returns "Held".
5. User enters Credit Card.
6. Payment Success.
7. Postgres Update: `INSERT reservation...`.
8. Redis Update: `DEL seat:A1` (Or update status to Sold).

## Output Checklist

✔ **Architecture:** Virtual Queue as a distinct "Dam" component  
✔ **Protection:** WAF/CDN layer for static waiting rooms  
✔ **Locking:** Redis for high-speed ephemeral locks  
✔ **Flow:** Token-based access control
