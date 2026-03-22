# Step 4 → High Level Design (HLD)

## Goal
System architecture for Online Gaming

## Architecture Diagram

```
       ┌───────────────┐
       │ Player Client │
       └───────▲───────┘
               │ UDP (Game)
               ├─────────────────────────┐ HTTP (Lobby)
      ┌────────▼─────────┐      ┌────────▼─────────┐
      │ Game Server      │      │ Matchmaker Svc   │
      │ (Stateful)       │      │ (Queue)          │
      └────────┬─────────┘      └────────┬─────────┘
               │                         │
      ┌────────▼─────────┐      ┌────────▼─────────┐
      │ Fleet Manager    │◄─────┤ Agones / K8s     │
      │ (Scaler)         │      │ (Orchestrator)   │
      └────────┬─────────┘      └──────────────────┘
               │
      ┌────────▼─────────┐
      │ Database         │
      │ (Postgres)       │
      └──────────────────┘
```

## Component Breakdown

### 1. Game Server (Dedicated)
- **Role:** The "Simulation". Runs the physics loop.
- **State:** Authoritative.
- **Lifespan:** Ephemeral (lasts 20 mins).
- **Deployment:** Docker Containers or Binary on VM.

### 2. Matchmaker (FlexMatch/OpenMatch)
- **Role:** Grouping.
- **Logic:** `AVG(Elo) ~ 1500` AND `Latency < 50ms`.
- **Output:** Game Session ID + IP:Port.

### 3. Fleet Manager (Agones on K8s)
- **Role:** Server lifecycle.
- **Task:** "Matchmaker needs a server".
- **Action:** Allocates a "Warm" server from pool. Moves it from `Ready` to `Allocated`.
- **Scaling:** If `Ready` buffer < 10%, spin up new nodes.

### 4. Client Side Prediction
- **Input:** Player moves.
- **Action:** Client moves character locally *immediately*.
- **Correction:** If Server says "No, you hit a wall", Client "snaps back" (Rubber band).

## Data Flows

### Flow: Enter Game
1. Client HTTP POST `/find_match`.
2. Matchmaker adds to Redis Queue (`region:us-east`, `rank:gold`).
3. Matchmaker Worker finds 100 people.
4. Worker calls Fleet Manager: "Give me a server".
5. Fleet Mgr returns `1.2.3.4:7777`.
6. Matchmaker returns IP to all 100 clients.
7. Clients UDP Connect to `1.2.3.4:7777`.

### Flow: Game Loop (60Hz)
1. **Input:** Process incoming UDP packets (Inputs).
2. **Simulate:** Move physics, check collisions, damage.
3. **Snapshot:** Serialize World State.
4. **Broadcast:** Send UDP snapshot to all.

## Output Checklist

✔ **Architecture:** Separation of Lobby (HTTP) vs Game (UDP)  
✔ **Orchestration:** Fleet Management (Agones/K8s) necessity  
✔ **Flow:** Matchmaking -> Allocation -> Connection  
✔ **Client:** Prediction logic integration
