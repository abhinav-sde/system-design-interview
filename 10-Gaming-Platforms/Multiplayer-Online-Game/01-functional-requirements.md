# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Multiplayer Online Game (FPS like COD/CS:GO or MOBA like LoL)

## Core Use Cases

### Gameplay
- **Movement:** Player moves, jumps, shoots.
- **State Sync:** See other players move/shoot in real-time.
- **Hit Registration:** "I shot him" -> Server confirms "Hit".
- **Lobby:** Matchmaking, finding a game.

### System Facing
- **Game Loop:** Server simulation (Tick rate).
- **Persistence:** Save stats (K/D ratio) after match.
- **Cheating:** Anti-cheat validation.

## Core Features (MVP)

✅ Dedicated Game Server (Authoritative)  
✅ Real-time State Replication (UDP)  
✅ Matchmaking Service (Skill Based)  
✅ Chat/Voice (touched upon in Communication, but essential here)  

## Optional Features (Nice-to-Have)

⭐ Replay System (Demo recording)  
⭐ Spectator Mode  
⭐ Inventory/Skins (Microtransactions)  

## Scope Boundaries

### In Scope
- The "Session" based gameplay (10-100 players).
- Fast-paced action (latency sensitive).

### Out of Scope
- MMO Persistent Worlds (WoW) - slightly different architecture (Sharding/Zoning), though concepts overlap. We focus on Session-based shooters.
- Game Engine rendering (Unity/Unreal details).

## Example Clarification Questions

**Q1:** Latency?  
**A:** Critical. > 100ms is unplayable for FPS. Target < 50ms.

**Q2:** Protocol?  
**A:** UDP. TCP is too slow (Head of Line blocking).

**Q3:** Architecture?  
**A:** **Client-Server (Authoritative)**. P2P is too easy to cheat (Host advantage).

**Q4:** Scale?  
**A:** 1 Million Concurrent Users (CCU). 100,000 active matches.

## User Workflows

### Workflow 1: Shooting (The Critical Path)
```
Player A clicks Mouse (Shoot).
Client A plays generic sound/animation immediately (Prediction).
Client A sends "Action: Shoot, Timestamp: T1" to Server.
Server rewinds time to T1 (Lag Compensation).
Server checks: "Was Enemy B in front of A at T1?".
Server confirms Hit.
Server sends "Player A killed B" to all clients.
```

### Workflow 2: Matchmaking
```
User clicks "Find Match".
Sent to Matchmaker Queue.
Matchmaker groups 10 players of similiar ELO.
Matchmaker requests Game Server Fleet: "Spin up instance".
Fleet returns IP:Port.
Clients connect to IP:Port.
```

## Key Challenges specific to Gaming
1.  **State Synchronization:** Keeping 100 clients in sync with 60 Hz server tick.
2.  **Lag Compensation:** Handling players with different pings (20ms vs 150ms).
3.  **Jitter:** Network flutter causing "rubber banding".

## Output Checklist

✔ **Architecture:** Authoritative Server Model  
✔ **Protocol:** UDP necessity  
✔ **Logic:** Lag Compensation & Prediction basics  
✔ **Flow:** Matchmaking -> Provisioning flow
