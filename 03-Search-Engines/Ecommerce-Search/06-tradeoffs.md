# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Ecommerce Search

## 1. Engine: Elasticsearch vs Database (SQL LIKE)

### Option A: Database (`LIKE %query%`)
**Pros:** No new infrastructure. Real-time consistency.
**Cons:** Slow full-table scans. No relevance scoring. No faceting.
**Verdict:** Only ok for <5,000 items. 100M items requires Search Engine.

### Option B: Elasticsearch/Solr (Chosen)
**Pros:** Inverted Index (Fast text). Columnar store (Fast aggs). Rich scoring.
**Cons:** Complexity. Eventual consistency. Memory hungry.

## 2. Text vs Structured Search

### Decision: Hybrid
- **Text:** Used for Title/Description. (Fuzzy, Stemming).
- **Structured:** Used for Brand, Size, Price. (Exact Match).
- **Tradeoff:** Text is CPU intensive. Structure is Memory intensive. Optimizing schema usage is key (use `keyword` for filters, `text` for search).

## 3. Real-time Updates: Push vs Pull

### Option A: Pull (Periodic Crawl)
*Mechanism:* Indexer runs every hour, scans SQL DB.
**Pros:** Simple.
**Cons:** 1-hour delay. Out-of-Stock items remain in search, causing frustration.

### Option B: Push (CDC/Event) - (Chosen)
*Mechanism:* SQL Insert -> Kafka -> Indexer.
**Pros:** Near Real-time (<5s).
**Cons:** Distributed system complexity (Msg ordering, race conditions).
*Verdict:* Ecommerce needs push for Inventory accuracy.

## 4. Ranking: Dynamic vs Static

### Option A: Static (Index Time)
*Mechanism:* Calculate score `(Reviews * Sales)` at indexing time. Store in `rank` field.
**Pros:** Fast Query (Sorting by int).
**Cons:** Update expensive. If sales spike *now*, index is stale.

### Option B: Dynamic (Query Time) - (Chosen)
*Mechanism:* `function_score` query using field values.
**Pros:** Immediate reaction to data changes. Personalization possible.
**Cons:** Slower query (Math calculated per hit).
*Optimization:* Use `rescore` window. Sort top 500 by simple static rank, then heavy dynamic rank on those 500.

## 5. Handling Variants (Grouping)

### Problem
Searching "Shirt" returns 50 results of same shirt in different colors/sizes. Spams results.

### Option A: Index Variants (SKU)
**Pros:** Precise filtering ("Red" shows only Red image).
**Cons:** Result clutter.

### Option B: Index Parents (Product)
**Pros:** Clean results (1 card per style).
**Cons:** Filter complexity (Searching "Red" must match Parent if *any* child is Red).

### Option C: Field Collapsing (Grouping) - (Chosen)
*Mechanism:* Index Variants. Query collapses on `parent_id`.
**Pros:** Best of both. filtering works, display is clean.
**Cons:** Expensive operation for cluster.

## Output Checklist

✔ **Engine:** SQL vs Lucene tradeoff  
✔ **Consistency:** Push model for stock accuracy  
✔ **Variants:** Field Collapsing strategy for grouping SKUs  
✔ **Efficiency:** Rescoring window for performance
