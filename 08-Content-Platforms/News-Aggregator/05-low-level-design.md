# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Ranking and Comment Trees

## Ranking Algorithm (Hacker News / Reddit)

**Hacker News Gravity:**
$$Score = \frac{(Votes - 1)^P}{(Time + 2)^G}$$
- **P (Gravity):** Controls how fast freshness decays.
- **Time:** Hours since submission.
- **Effect:** A post with 100 votes from yesterday < Post with 10 votes from 1 hour ago.

**Optimization:**
- Do not re-calculate every second.
- **Bucketing:** Only re-calc when Post gets new vote OR every N minutes.
- **Score Stability:** Rank doesn't change much after 24 hours. Stop calculating.

## Storing Nested Comments

**Problem:** `SELECT * FROM comments WHERE parent_id = X` only gets 1 level. We need recursive fetch.

### Approach 1: Adjacency List (Naive)
`id, parent_id, content`.
**Pros:** Simple insert.
**Cons:** Recursive SQL or N+1 queries to build tree. Slow reads.

### Approach 2: Materialized Path (Recommended)
`id, path, content`.
- Path: `1/5/12` (Comment 12 is child of 5, child of 1).
- **Query:** `SELECT * FROM comments WHERE path LIKE '1/%' ORDER BY path`.
- **Pros:** 1 Query to fetch full tree. Sorting by path orders the tree visually.
- **Cons:** Moving subtrees is hard (String manipulation).

### Approach 3: Closure Table
Separate table `ancestor, descendant, depth`.
**Pros:** Best flexibility.
**Cons:** Huge table size ($O(N^2)$ worst case).

**Verdict:** **Materialized Path** is best balance for Reddit-style "Static" trees (Comments rarely move).

## Feed Construction (Pull vs Push)

### Pull Model (Fan-out on Read)
*Used for Small users.*
- Fetch top posts from all 50 subscribed user tables.
- Merge in memory.
- **Pros:** Cheap Writes.
- **Cons:** Slow Reads.

### Push Model (Fan-out on Write)
*Used for Celebrity posts.*
- When `r/announcements` posts: Push ID to all 10M subscribers' pre-computed Redis lists.
- **Pros:** Fast Reads.
- **Cons:** Write amplification.

**Hybrid:**
- Normal users: Pull.
- Hot subreddits: Cache independently and Merge at Edge.

## Output Checklist

✔ **Algo:** Gravity based ranking formula explained  
✔ **Schema:** Materialized Path solution for Nested Comments  
✔ **Feed:** Pull vs Push vs Hybrid model for Timeline generation
