# Step 4 → High Level Design (HLD)

## Goal
System architecture for Last Mile Logistics

## Architecture Diagram

```
       ┌───────────────────────────────┐
       │     Driver App (Offline)      │
       │    (Scanner / Nav / Camera)   │
       └──────────────▲────────────────┘
                      │
           ┌──────────┴──────────┐
           │     Sync Engine     │ (Data sync when online)
           └──────────▲──────────┘
                      │
       ┌──────────────▼────────────────┐
       │         API Gateway           │
       └─────┬───────────────────┬─────┘
             │                   │
    ┌────────▼───────┐     ┌─────▼──────┐        ┌─────────────┐
    │Logistics Svc   │     │Manifest    │        │Route Svc    │
    │(State/Custody) │     │Ingest      │        │(Optimization│
    └────────┬───────┘     └─────┬──────┘        │ Engine)     │
             │                   │               └──────┬──────┘
    ┌────────▼───────┐     ┌─────▼──────┐               │
    │PackageDB       │     │Sorting     │        ┌──────▼──────┐
    │(NoSQL)         │     │Center DB   │        │Routes Cache │
    └────────┬───────┘     └────────────┘        └──────┬──────┘
             │                                          │
    ┌────────▼───────┐                           ┌──────▼──────┐
    │Proof Of        │                           │Compute Grid │
    │Delivery (S3)   │                           │(Overnight)  │
    └────────────────┘                           └─────────────┘
```

## Component Breakdown

### 1. Manifest Ingest
- Receives big files from Upstream (Warehouses).
- "Station A expects 50,000 packages tomorrow".

### 2. Route Optimization Engine (The Brain)
- **Batch Mode:** 
  - Takes 50,000 packages.
  - Groups geospatially (Clustering).
  - Solves TSP for each cluster.
  - Outputs: 1000 Routes (IDs).
- **Assigner:** Matches Route ID -> Block ID -> Driver.

### 3. Logistics Service (State)
- Tracks package lifecycle:
  - `AT_STATION` -> `WITH_DRIVER` -> `DELIVERED`.
- **Chain of Custody:** Driver accepting route = Legal transfer of liability.

### 4. Driver App (Thick Client)
- Downloads **Entire Route Data** (50 stops) at start.
- Logic runs locally (Scan validation, Next stop).
- Uploads results (Delivered/Failed) asynchronously.

## Data Flows

### Flow: The Night Before (Planning)
1. **Ingest Svc** receives manifest for Station NYC-1.
2. **Compute Grid** runs clustering (K-Means) + Routing (OR-Tools).
3. Generates 500 Routes.
4. Saves to **Routes Cache**.

### Flow: Morning Pickup
1. Driver arrives. App calls `POST /block/check-in`.
2. System assigns `Route-99`.
3. App downloads `Route-99` Manifest (List of 50 pkg IDs).
4. Driver scans physical package.
5. App verifies: "Correct package" (Local check).
6. Driver finishes loading. App calls `POST /route/start` (Syncs status).

### Flow: Delivery
1. App guides to Address.
2. Driver Scans Pkg.
3. Driver takes Photo.
4. App stores Photo + GPS locally.
5. App marks `Stop 1` complete. Route to `Stop 2`.
6. Background Thread uploads `Stop 1` data to Server.

## Output Checklist

✔ **Offline-First:** Thick client architecture  
✔ **Batch Optimization:** Separate Compute Grid for routing  
✔ **State:** Logistics Service managing custody  
✔ **Flow:** Separation of Planning (Night) and Execution (Morning)
