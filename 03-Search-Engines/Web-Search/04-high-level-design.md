# Step 4 → High Level Design (HLD)

## Goal
System architecture for Web Search Engine

## Architecture Diagram

```
      ┌─────────────────────────────────┐
      │       USER (Browser/App)        │
      └──────────────▲──────────────────┘
                     │ Query: "best shoes"
                     ▼
      ┌─────────────────────────────────┐
      │        Load Balancer            ├──► [Autocomplete Svc]
      └──────────────┬──────────────────┘
                     │
      ┌──────────────▼──────────────────┐
      │         Query Service           │                 ┌──────────────┐
      │     (Coordinator/Aggregator)    ├────────────────►│  Cache       │
      └──────────────┬──────────────────┘                 │ (Redis/Memc) │
                     │                                    └──────────────┘
                     │ (Scatter-Gather)
    ┌────────────────┼────────────────────────┐
    │                │                        │
┌───▼───┐        ┌───▼───┐                ┌───▼───┐
│Shard 1│        │Shard 2│      ...       │Shard N│  (Index Servers)
└───────┘        └───────┘                └───────┘
    ▲                ▲                        ▲
    │                │                        │
    └────────────────┼────────────────────────┘
                     │ (Index Updates)
                     │
          ┌──────────┴──────────┐
          │      Indexer        │  ◄── MapReduce / Spark
          │  (Pipeline/Builder) │
          └──────────┬──────────┘
                     │
           ┌─────────▼──────────┐
           │   BigTable / HDFS  │  (Document Store)
           └─────────┬──────────┘
                     │
          ┌──────────▼──────────┐
          │       Crawler       │
          │     (URL Scheduler) │
          └─────────────────────┘
                     ▲
                     │
              INTERNET (Web)
```

## Component Breakdown

### 1. Crawler (The Spider)
- **URL Frontier:** Prioritized Queue (Redis/Kafka) deciding *what* to crawl next.
- **Fetcher:** DNS optimized worker that downloads HTML.
- **Content Filter:** Dedup, Spam check, Robots.txt check.
- **Link Extractor:** Finds new URLs and feeds back to Frontier.

### 2. Document Store (Raw Data)
- **Storage:** BigTable or HBase.
- **Schema:** `RowKey: URL_Hash`, `Col: Content, Metadata, Links`.

### 3. Indexer (The Builder)
- **Offline:** MapReduce jobs re-build index periodically.
- **Online (Incremental):** Kafka stream updates index for Freshness (e.g., News).
- **Task:** Tokenize, Remove Stopwords, Stemming, Build Posting Lists.

### 4. Index Shards (Serving Layer)
- **Partitioning:** Document Partitioning (each shard holds random subset of docs).
- **Structure:** Inverted Index in RAM/SSD.
- **Responsibility:** Receive query "shoes", find DocIDs, calculate "Local Score" (BM25).

### 5. Query Service (Aggegator)
- **Frontline:** Receives user query.
- **Step 1:** Check Cache.
- **Step 2:** Dispatch to **ALL** N Shards parallelly (Scatter).
- **Step 3:** Receive Top K results from each shard (Gather).
- **Step 4:** Merge and Re-Rank (Global Ranking using ML/PageRank).
- **Step 5:** Fetch Snippets from Doc Store (or snippet cache).
- **Step 6:** Return JSON.

## Critical Algorithms

### Ranking (The Secret Sauce)
1.  **Retrieval (Fast):** Boolean Logic + BM25 (Term Frequency).
2.  **Static Rank (Quality):** PageRank (Link analysis - independent of query).
3.  **Dynamic Rank (Relevance):** Gradient Boosted Decision Trees (GBDT) using clicks, query history, etc.

### Sharding Strategy
**Document Partitioning (Local Index)**
- **How:** Doc A -> Shard 1, Doc B -> Shard 2.
- **Query:** Broadcast to ALL shards.
- **Pros:** Easy to manage, load is balanced.
- **Cons:** Fan-out overhead (Tail latency is bounded by slowest shard).
- **Verdict:** Use this (Industry Standard).

*(Alternative: Term Partitioning - "A-M" on Shard 1... creates hotspots for common words)*.

## Data Flow: The Life of a Query
1.  User searches "Apple".
2.  Query Svc sends "Apple" to Shards 1..1000.
3.  Each Shard looks up "Apple" in Inverted Index.
4.  Each Shard finds 10,000 matches, scores them, returns Top 10.
5.  Query Svc receives 10,000 docs (10 * 1000 shards).
6.  Query Svc applies Heavy Re-Ranker on these 10,000.
7.  Top 10 selected.
8.  Snippets generated.
9.  Returned to user.

## Output Checklist

✔ **Architecture:** Crawler -> Indexer -> Query flow  
✔ **Sharding:** Document Partitioning chosen  
✔ **Components:** URL Frontier and Scatter-Gather logic  
✔ **Ranking:** Separation of retrieval (BM25) and re-ranking
