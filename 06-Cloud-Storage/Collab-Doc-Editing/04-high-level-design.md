# Step 4 → High Level Design (HLD)

## Goal
System architecture for Real-Time Editor

## Architecture Diagram

```
       ┌───────────────┐        ┌───────────────┐
       │ User A (Web)  │        │ User B (Web)  │
       └───────▲───────┘        └───────▲───────┘
               │                        │
               │ WebSocket              │ WebSocket
      ┌────────▼────────────────────────▼────────┐
      │          Load Balancer (Nginx)           │
      │   (Hash Routing by Document ID)          │
      └─────────────────────┬────────────────────┘
                            │
                  ┌─────────▼─────────┐
                  │ Editing Session   │ ◄─── In-Memory OT Engine
                  │ Server (Stateful) │      (Handles Doc_123)
                  └─────┬────────┬────┘
                        │        │
           ┌────────────▼──┐  ┌──▼────────────┐
           │ Cache (Redis) │  │ MSG Queue     │ (Async Save)
           │ (PubSub)      │  │ (Kafka)       │
           └───────────────┘  └──────┬────────┘
                                     │
                             ┌───────▼────────┐
                             │ Persistence    │
                             │ Service        │
                             └───────┬────────┘
                                     │
                             ┌───────▼────────┐
                             │ DB (NoSQL)     │
                             │ (Snapshots)    │
                             └────────────────┘
```

## Component Breakdown

### 1. Load Balancer (Review)
- **Logic:** Must support **WebSockets**.
- **Routing:** Consistent Hashing on `DocID`.
- **Reason:** `Doc_123` traffic *must* go to `Server_5`. If `Server_5` knows the state, it can merge ops efficiently.

### 2. Editing Session Server
- **Stateful:** Holds current Document in RAM.
- **OT Engine:** Receives Op A and Op B. Transforms them. Broadcasts result.
- **Throttle:** Batches ops every 500ms to save DB writes (Write-Behind).

### 3. Persistence Worker
- Reads ops from Kafka.
- Appends to `Operations_Log` table.
- Every N ops, creates new `Snapshot` and saves to storage.

### 4. Redis PubSub (Cross-Server Awareness)
- Used for "Presence" (Who is online?) if users are split (Rare, better to keep on same server).

## Data Flows

### Flow: Editing
1. User A types "K".
2. Client sends `Op1: Insert(0, K)` to Server.
3. Server applies Op1 to Memory.
4. Server broadcasts `Op1` to User B.
5. Server pushes `Op1` to Kafka (for backup).

### Flow: New User Joins
1. User C requests `Doc_123`.
2. LB routes to Active Server.
3. Server sends `Snapshot (v100)` + `Pending Ops`.
4. User C Client reconstructs state.
5. User C establishes WebSocket.

## Output Checklist

✔ **Architecture:** Stateful Session Servers with Sticky Routing  
✔ **Write-Behind:** Async persistence via Kafka  
✔ **Protocol:** WebSocket for full-duplex comms  
✔ **Bootstrap:** Snapshot + Log replay for joining
