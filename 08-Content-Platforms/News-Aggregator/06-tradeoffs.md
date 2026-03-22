# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for News Aggregator

## 1. Comment Consistency: Strong vs Eventual

### Option A: Eventual (DynamoDB)
**Pros:** Scale.
**Cons:** "Orphan" comments. If I reply to Parent, and Parent deletion hasn't propagated, my comment floats in void.
**Verdict:** User experience is weird.

### Option B: Strong (SQL) - (Chosen)
**Pros:** Referential integrity (Foreign Keys).
**Cons:** Harder to scale writes.
**Mitigation:** Shard SQL by `PostID`. All comments for Post X live on Shard Y. ACID guaranteed within a thread.

## 2. Ranking: Real-time vs Batch

### Option A: Real-time (On every vote)
**Pros:** Instant feedback.
**Cons:** CPU melting.
**Verdict:** Impossible.

### Option B: Batch/Jittered - (Chosen)
**Pros:** Update score every N votes or M minutes.
**Cons:** Lag (Post takes 5 mins to appear in Hot).
**Verdict:** Acceptable trade-off.

## 3. Feed Personalization: Computed vs Cached

### Option A: Computed on fly
**Pros:** Always fresh. Can inject ML recs easily.
**Cons:** High Latency.
**Verdict:** Use for "Best" sorting (Personalized).

### Option B: Global Cache (CDN)
**Pros:** Instant.
**Cons:** Same for everyone.
**Verdict:** Use for "r/all" or "r/popular" (Anonymous users).

## 4. Vote Storage: Row vs Counter

### Option A: Counter only (`votes = 55`)
**Pros:** Tiny.
**Cons:** User can vote twice. Can't audit.

### Option B: Row per Vote (`User A voted Post B`)
**Pros:** Integrity. Change vote allowed.
**Cons:** Billion rows.
**Verdict:** **Hybrid**. Store Rows in Cassandra (Log). Aggregate to Counters in Redis (for Display).

## Output Checklist

✔ **Consistency:** SQL Sharding by PostID for integrity  
✔ **Ranking:** Batch update rationale  
✔ **Storage:** Hybrid Vote storage (Log for audit, Counter for display)  
✔ **Caching:** Stratified caching based on User Type (Anon vs Logged in)
