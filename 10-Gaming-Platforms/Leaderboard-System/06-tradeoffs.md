# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Rankings

## 1. DB Choice: Redis vs SQL

### Option A: SQL (`ORDER BY score DESC`)
**Pros:** Easy. ACID.
**Cons:** **Rank Calculation is O(N)** or O(log N) with index. But `Select COUNT(*) where Score > MyScore` acts like a table scan or index walk. Slow at 10M rows.
**Verdict:** SQL is for backup. **Redis (Skip List)** is for Rank operations.

## 2. Real-time vs Periodic

### Option A: Real-time (Exact)
**Pros:** Instant feedback.
**Cons:** Hard to scale to Billions.
**Verdict:** Use for Top 1000 and "Around Me".

### Option B: Periodic (Batched)
**Pros:** Easy scale. (MapReduce job every hour).
**Cons:** "I just beat the high score, why am I not #1?".
**Verdict:** Use for "Percentile" stats (e.g., "You are in Top 5%").

## 3. Global vs Partitioned

### Option A: One Global List
**Pros:** Simple.
**Cons:** Contention.

### Option B: Country/Clan Lists
**Pros:** Infinite scale (Partition by CountryID). Users care more about local rank anyway.
**Verdict:** **Hybrid**. Maintain 1 Global List (High value) and N Local Lists (High engagement).

## 4. Sharding Strategy

### Option A: Hash Sharding
**Pros:** Even distribution.
**Cons:** Cannot calculate Global Rank efficiently.

### Option B: Range Sharding - (Chosen)
**Pros:** Can calculate Global Rank.
**Cons:** Rebalancing required.
**Verdict:** Use Range Sharding for Global Leaderboard if size > Redis RAM limit.

## Output Checklist

✔ **Technology:** Redis vs SQL performance comparison  
✔ **User Exp:** Real-time vs Periodic tradeoffs  
✔ **Partitioning:** Geographic partitioning benefits  
✔ **Sharding:** Hash vs Range strategy detailed
