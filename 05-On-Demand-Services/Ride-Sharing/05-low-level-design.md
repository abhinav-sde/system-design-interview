# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Geospatial Indexing and Trip State Machine

## Geospatial Indexing (Approaches)

### Option A: SQL (PostGIS)
`SELECT * FROM drivers WHERE ST_Distance(...) < 500m`.
- **Pros:** Precise.
- **Cons:** Slow for high write volume (300k TPS). Index locking issues.

### Option B: Redis Geo (Geohash) - (Chosen)
Redis `GEOADD` and `GEORADIUS` use **Geohashes** (Z-Order Curves).
- Maps 2D coordinates to 1D string/int.
- Points near each other have similar prefixes.
- `sf_drivers` sorted set stores all active driver IDs.

```redis
GEOADD city_sf -122.4194 37.7749 "driver_1"
GEORADIUS city_sf -122.43 37.77 1 km WITHDIST ASC COUNT 10
```

### Option C: Google S2 Libraries (Hilbert Curve)
Uber uses S2. Maps sphere to 1D 64-bit integer.
- **Cell ID:** Hierarchical. Level 12 ~2km area.
- **Sharding:** Use Cell ID to route to dispatch server.

## Trip State Machine (PostgreSQL)

```sql
CREATE TYPE trip_status AS ENUM (
  'CREATED', 'MATCHING', 'ASSIGNED', 'PICKUP', 'DROPOFF', 'COMPLETED', 'CANCELLED'
);

CREATE TABLE trips (
    trip_id UUID PRIMARY KEY,
    rider_id UUID,
    driver_id UUID,
    status trip_status,
    fare DECIMAL(10, 2),
    created_at TIMESTAMP,
    row_version INT -- For Optimistic Locking
);
```

**State Transition Logic (Idempotency):**
```python
def accept_ride(trip_id, driver_id):
    with db.transaction():
        trip = db.get(trip_id)
        if trip.status != 'MATCHING':
            raise Error("Too late, ride gone")
        
        # Optimistic Locking
        updated = db.query("""
            UPDATE trips 
            SET status = 'ASSIGNED', driver_id = :d_id 
            WHERE trip_id = :t_id AND status = 'MATCHING'
        """)
        
        if updated == 0:
            raise Error("Race condition lost")
            
        update_driver_status(driver_id, 'BUSY')
```

## Push Notifications (Dispatch)

Use **WebSocket / MQTT** (better battery than HTTP polling).
- **Topic:** `driver/{driver_id}/offers`.
- **Payload:**
  ```json
  {
    "type": "RIDE_OFFER",
    "trip_id": "T-100",
    "pickup": { "lat": 37.7, "long": -122.4 },
    "rating": 4.9,
    "expires_at": 1678910000
  }
  ```

## Output Checklist

✔ **Indexing:** Redis Geo/S2 theory explained  
✔ **Schema:** Trip table with Optimistic Locking  
✔ **Concurrency:** DB Transaction logic for race conditions  
✔ **Comms:** MQTT for battery-efficient offers
