# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Sharding and Tie-Breaking

## 1. Global Leaderboard Sharding (The Hard Problem)

If we have 1 Billion Users, a single Redis instance runs out of RAM/CPU.
**Naive Sharding:** `Hash(UserID) % N`.
- **Issue:** User A is on Shard 1, User B on Shard 2. Who is Rank 1? You cannot know without querying ALL shards and merging.
- **Merge Cost:** Sorting N shards is slow for "Global Rank".

**Solution: Fixed Range Sharding**
Shard by **Score Range**.
- **Shard 1:** Scores 0 - 10,000.
- **Shard 2:** Scores 10,001 - 50,000.
- **Shard 3:** Scores 50,001 - Infinity.
- **Logic:**
  - To find Rank 1, Query Shard 3.
  - To find Rank of User with Score 5000: User is in Shard 1. Rank = (Count of Shard 3 + Count of Shard 2) + Local Rank in Shard 1.
- **Pros:** Precise Global Rank.
- **Cons:** **Hotspots**. If everyone starts at 0, Shard 1 melts. Balance shifts as game matures.

## 2. Tie Breaking

**Scenario:** User A gets 500 points at 10:00. User B gets 500 points at 10:05.
- **Redis Default:** Sorts lexicographically by UserID (Random).
- **Requirement:** User A should be higher (First mover advantage).

**Technique: Decimal Timestamp Injection**
- $Score_{Final} = Score_{Real} + \frac{1}{Timestamp}$.
- **Better:** $Score_{Stored} = (Score_{Real} \times 10^{10}) + (MAX\_TIME - Timestamp)$.
- **Example:**
  - Score 500. Time 100. Stored: `5000000009900`.
  - Score 500. Time 200. Stored: `5000000009800`.
  - Higher stored value wins.
- **Display:** Client strips the suffix to show "500".

## 3. High Throughput Optimizations

**Problem:** 50k writes/sec.
**Solution: Probabilistic Updates (Stream processing)**
- Only update Leaderboard if Score > Threshold.
- Or buffer updates in App Server and send `ZINCRBY` every 2 seconds (Batching).

**For "Approximate" Ranks (Top 1%):**
- Use **Histogram / T-Digest**.
- Buckets: "Scores 1000-2000: 50k users".
- Rank is estimated by summing buckets. Extremely fast, low memory.

## Output Checklist

✔ **Sharding:** Range-based partitioning logic for Global Rank  
✔ **Algorithm:** Timestamp injection for Tie-Breaking  
✔ **Math:** Formula for composite score generation  
✔ **Optimization:** Histogram approach for approximate ranks
