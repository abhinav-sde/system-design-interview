# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Web Search

## 1. Index Sharding: Document vs Term Partitioning

### Option A: Term Partitioning
*Mechanism:* Keys 'A-K' on Shard 1, 'L-Z' on Shard 2.
**Pros:** Multi-word queries hit fewer shards (`apple` only hits Shard 1).
**Cons:** **Hotspots**. 'The', 'And', 'Justin Bieber' overload specific shards. Storage imbalance.
**Failure:** If Shard 1 dies, you lose all words starting with 'A'.

### Option B: Document Partitioning (Chosen)
*Mechanism:* Doc ID 1 on Shard 1, Doc ID 2 on Shard 2 (Random).
**Pros:** Perfectly balanced load. Hot words distributed evenly.
**Cons:** **Fan-out**. Every query must hit ALL shards.
**Verdict:** Industry standard. The fan-out latency is managed by parallel queries (Scatter-Gather).

## 2. Crawler: BFS vs DFS vs Priority

### Option A: BFS (Breadth-First)
**Pros:** Easy.
**Cons:** Might crawl unimportant "Deep" pages of a spam site before homepage of CNN.

### Option B: Priority Queue (Chosen)
**Mechanism:** Score URLs based on `PageRank` or `UpdateFrequency`.
**Pros:** High quality pages crawled first/more often.
**Cons:** Complexity in scheduler. Starvation of new sites.

## 3. Index Updates: Real-time vs Batch

### Option A: Complete Rebuild (Batch)
**Pros:** Optimally compressed index. Simple logic.
**Cons:** Results are days old.

### Option B: Aux Index (LSM Tree) (Chosen)
*Mechanism:* 
- Main Index (Large, Read-only, Batch built weekly).
- Delta Index (Small, RAM-based, Updated instantly).
- Query = Merge(Main, Delta).
**Pros:** Freshness + Performance.
**Cons:** Query logic complexity. Delta index needs compaction.

## 4. Query Caching: Result vs List Caching

### Option A: Result Cache
*Mechanism:* Cache Key = "query string". Value = "Final HTML/JSON".
**Pros:** Fast-return for common queries ("Facebook", "Youtube").
**Cons:** Low hit rate for long-tail queries.

### Option B: Posting List Cache
*Mechanism:* Cache Key = "term". Value = "List of DocIDs".
**Pros:** Reusable. `apple pie` uses cached `apple` list and cached `pie` list.
**Cons:** Higher compute to merge lists.
**Verdict:** Use **Both**. Result cache for Top 10%, Posting cache for rest.

## 5. Ranking: Precision vs Latency

### Decision: Multi-Stage Ranking
It is too slow to run complex ML on 1 million docs.
- **Stage 1:** Cheap storage ranking (Static PageRank) -> Select 100K.
- **Stage 2:** Relevant scoring (BM25) -> Select 1000.
- **Stage 3:** Heavy ML (Gradient Boost / Neural Net) -> Select 10.
- **Tradeoff:** Accept slightly lower recall for sub-second latency.

## Output Checklist

✔ **Sharding:** Document Partitioning justified (Hotspot avoidance)  
✔ **Updates:** Main + Delta Index/LSM strategy  
✔ **Ranking:** Multi-stage funnel strategy explained  
✔ **Caching:** Split strategy (Result vs Posting)
