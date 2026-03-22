# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Sync Protocol and Route Optimization

## Offline Sync Protocol (Differential Sync)

Driver app behaves like git.
**State Vector:** `[RouteID, Version]`

**Local DB (SQLite on Android):**
```sql
CREATE TABLE stops (
    stop_id TEXT,
    sequence INT,
    lat DOUBLE,
    lng DOUBLE,
    status TEXT -- PENDING, COMPLETED, FAILED
);

CREATE TABLE sync_queue (
    event_id UUID,
    event_type TEXT, -- SCAN, PHOTO
    payload BLOB,
    created_at TIMESTAMP
);
```

**Sync Logic:**
1. **Upload:** Background worker polls `sync_queue`. Sends HTTP `POST /batch`.
   - On 200 OK -> Delete from queue.
   - On 500/Timeout -> Exponential Backoff.
2. **Conflict:** Server is Source of Truth. If server says "Pkg Cancelled", App updates local DB on next sync.

## Route Optimization (OR-Tools)

Google OR-Tools is industry standard for VRP.

```python
def solve_vrp(packages, num_drivers):
    # 1. Distance Matrix
    # Pre-calculated table of drive times between all pairs of stops
    matrix = map_service.get_matrix(packages) 
    
    # 2. Constraints
    manager = pywrapcp.RoutingIndexManager(len(packages), num_drivers, depot)
    routing = pywrapcp.RoutingModel(manager)
    
    # Add Time Windows (Must deliver between 9 AM - 5 PM)
    time_dimension = routing.AddDimension(callback, 30, 24000, ...)
    
    # 3. Solve
    solution = routing.SolveWithParameters(search_parameters)
    
    # 4. Extract
    return format_routes(solution)
```

## Barcode Scanning (Client Side)

**ZXing / ML Kit:**
- Use On-Device ML to detect barcodes in camera frame.
- **Validation:** Match scanned string `1Z999...` against local SQLite set `expected_packages`.
- **Feedback:** Sound/Haptic feedback instantly (Zero latency).

## Geofencing Logic

To ensure driver is AT the house (not sitting in car).
1. **Stop Coords:** (Lat A, Lng A).
2. **Driver Coords:** (Lat B, Lng B).
3. **Check:** `Distance(A, B) < 50 meters`.
4. If False -> Prompt: "Are you sure you're at the location? GPS looks far."

## Output Checklist

✔ **Sync:** Queue-based offline sync detailed  
✔ **Algorithm:** OR-Tools (VRP) implementation pseudo-code  
✔ **Client:** SQLite + ML Kit usage  
✔ **Validation:** Geofencing check logic
