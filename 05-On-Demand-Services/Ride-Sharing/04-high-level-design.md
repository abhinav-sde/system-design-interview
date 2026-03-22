# Step 4 → High Level Design (HLD)

## Goal
System architecture for Ride Hailing

## Architecture Diagram

```
       ┌───────────────────────────────┐           ┌───────────────────────────────┐
       │           Rider App           │           │          Driver App           │
       └──────────────▲────────────────┘           └──────────────┬────────────────┘
                      │                                           │
                      │ HTTP (Request Ride)                       │ WebSocket/UDP (GPS)
                      │                                           │
       ┌──────────────▼────────────────┐           ┌──────────────▼────────────────┐
       │         API Gateway           │           │         Location Svc          │
       │                               │           │    (Ingest & Geo Index)       │
       └──────────────┬────────────────┘           └──────────────┬────────────────┘
                      │                                           │
    ┌─────────────────┼────────────────────────┐                  │
    │                 │                        │                  │
┌───▼───┐         ┌───▼───┐               ┌────▼─────┐            │
│Trip   │         │Dispat-│               │Pricing   │            │
│Service│         │cher   │               │Service   │            │
└───┬───┘         └───┬───┘               └──────────┘            │
    │                 │                                           │
┌───▼───┐         ┌───▼──────┐                                    │
│TripDB │         │Redis Geo │ ◄──────────────────────────────────┘
│(SQL)  │         │Cluster   │ (Drivers Update here)
└───────┘         └──────────┘
```

## Component Breakdown

### 1. Location Service (The Firehose)
- **Protocol:** UDP or WebSocket (for battery).
- **Action:** Receives `(Lat, Long, DriverID)`.
- **Write:** Updates Redis Geo Index `GEOADD city_SF driver_123 -122.4 37.7`.
- **Archive:** Pushes to Kafka -> Cassandra (History).

### 2. Dispatcher (The Matchmaker)
- **Trigger:** Rider requests ride.
- **Query:** `GEORADIUS city_SF -122.4 37.7 2km WITHDIST`.
- **Logic:**
  - Get nearest 10 drivers.
  - Filter: `Status == AVAILABLE`.
  - Filter: `CarType == XL`.
  - Send "Offer" to Driver 1.
  - If Timeout (15s), send to Driver 2.

### 3. Trip Service (The State Machine)
- **DB:** PostgreSQL (ACID required).
- **States:** CREATED -> MATCHING -> ASSIGNED -> PICKED_UP -> DROPPED_OFF -> PAID.
- **Consistency:** Ensures Driver isn't double-booked.

### 4. Pricing Service (Surge)
- **Algorithm:** Checks demand (Open Apps) vs Supply (Available Drivers) in a GeoHash Grid.
- **Output:** Multiplier (1.5x) valid for 2 minutes.

## Data Flows

### Flow: Location Update
1. Driver App sends GPS packet.
2. Location Svc determines Driver's City (Sharding Key).
3. Updates in-memory Redis Set.
4. *Expiry:* Redis Key TTL = 10s. If driver loses signal, they drop off map auto-magically.

### Flow: Requesting a Ride
1. Rider calls `POST /trips/request`.
2. **Trip Svc** creates trip ID `T-100` (State: CREATED).
3. Calls **Dispatcher**.
4. **Dispatcher** queries **Redis Geo** for drivers near Rider.
5. **Dispatcher** sends Notification to Drive D1.
6. D1 clicks Accept.
7. **Dispatcher** calls **Trip Svc**: `Assign(T-100, D1)`.
8. Trip Svc updates DB (State: ASSIGNED).
9. Driver Status update: `AVAILABLE` -> `BUSY`.

## High Availability Strategy
- **City Sharding:** If Redis `us-east-nyc` fails, only NYC is down. SF works fine.
- **Ring Pop / Gossip:** Application layer routing to handle ephemeral state.

## Output Checklist

✔ **Components:** Location Svc vs Dispatcher separation  
✔ **Geo-Indexing:** Redis GEORADIUS Usage  
✔ **State Mgmt:** Trip Service with ACID DB  
✔ **Flow:** Step-by-step Request -> Accept flow
