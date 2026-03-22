# Step 4 → High Level Design (HLD)

## Goal
System architecture for Ranking

## Architecture Diagram

```
       ┌───────────────┐
       │ User (Game)   │
       └───────▲───────┘
               │
      ┌────────▼─────────┐
      │ Score API        │
      │ (Validation)     │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐       ┌───────────────┐
      │ Write Manager    │──────►│ Audit DB      │
      │ (Leaderboard)    │       │ (SQL History) │
      └────────┬─────────┘       └───────────────┘
               │ ZADD
      ┌────────▼─────────┐
      │ Redis Master     │ ◄── Main Leaderboard (ZSET)
      └────────┬─────────┘
               │ Replication
      ┌────────▼─────────┐
      │ Redis Replica    │ ◄── Read-Only (Top 100)
      │ (Pool)           │
      └──────────────────┘
```

## Component Breakdown

### 1. Score API
- **Role:** Interface.
- **Logic:** Basic validation. Rate limiting.

### 2. Redis (The Engine)
- **Data Structure:** Sorted Set (`ZSET`).
- **Algorithm:** Skip List. Allows `O(log N)` insert and search.
- **Operations:**
  - `ZADD leaderboard 5000 user_A` (Update).
  - `ZREVRANGE leaderboard 0 9` (Top 10).
  - `ZREVRANK leaderboard user_A` (My Rank).

### 3. Audit DB (SQL)
- **Role:** Permanent Record.
- **Why:** Redis is in-memory. If it crashes (and AOF fails), we lose data. SQL provides durability and history.
- **Flow:** Async write to SQL after Redis update.

### 4. Read Replicas
- **Role:** Scale Reads.
- **Config:** 5-10 Slaves. Client Load Balances reads across them.

## Data Flows

### Flow: Update Score
1. API receives `Score: 5000`.
2. Validates integrity.
3. Calls Redis Master: `ZADD global_lb 5000 user_id`.
4. Emits event to Kafka -> SQL Persister.

### Flow: Get "Around Me"
1. Read Replica: `ZREVRANK global_lb user_id` -> Returns `Rank: 4200`.
2. Read Replica: `ZRANGE global_lb 4195 4205`.
3. Returns list of 11 users centered on requester.

## Output Checklist

✔ **Tech Stack:** Redis ZSET as the core engine  
✔ **Persistence:** SQL Audit log for durability  
✔ **Scaling:** Master-Slave architecture for Read Scaling  
✔ **Operations:** ZADD/ZREVRANK command usage
