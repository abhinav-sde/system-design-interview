# Step 3 → Estimate Scale

## Goal
Estimate capacity for a robust Ecommerce Search (100M Products)

## Storage Estimation

### Product Index
- **Doc Count:** 100 Million products.
- **Doc Size:** 5 KB (JSON with attributes: Title, Desc, Variants, Prices).
- **Raw Data:** 100M * 5KB = 500 GB.
- **Replication (x3):** 1.5 TB.
- **Index Overhead:** Inverted Index + Doc Values (for sorting/agg) ≈ 1x Raw Data.
- **Total Storage:** ~1 - 2 TB.
- **Constraint:** Can fit in memory of a small cluster easily.

## Traffic Estimation

### Query Traffic
- **DAU:** 50 Million shoppers (heavy day).
- **Searches/User:** 5 searches.
- **Total:** 250M searches/day.
- **QPS:** 250M / 86400 ≈ **3,000 QPS**.
- **Peak (Black Friday 10x):** 30,000 QPS.

### Indexing Traffic (Updates)
- **High Volatility:** Price/Stock changes.
- Assume 20% of catalog updates daily.
- 20M updates / 86400 ≈ **230 updates/sec**.
- **Peak Updates:** Bulk price changes (100K/sec).

## Compute Infrastructure

### Search Cluster (Elasticsearch/Solr)
- **Data Size:** 1 TB.
- **Shard Sizing:** Max 50GB per shard for performance.
- **Shards:** 1 TB / 50 GB = 20 Shards.
- **Nodes:**
  - 3 Master Nodes (Cluster state).
  - 5-10 Data Nodes (High CPU/RAM for Aggregations).
  - **RAM:** 64GB per node (Allocating 32GB to JVM Heap).

## Bandwidth Estimation

### Search Results
- 30K QPS * 20KB (JSON Response) = 600 MB/sec.
- Requires internal network optimization but standard for data centers.

## Comparison: Web Search vs Ecommerce Search

| Metric | Web Search | Ecommerce Search |
|--------|------------|------------------|
| **Doc Count** | 10 Billions | 100 Millions |
| **Doc Size** | 100 KB | 5 KB |
| **Query Complexity** | Simple Text | Complex Filters/Aggs |
| **Update Freq** | Low (Days) | High (Seconds - Stock) |
| **Ranking** | Link Analysis | Business Metrics |

## Output Checklist

✔ **Catalog Size:** 100M items  
✔ **Cluster Sizing:** 1TB Data -> ~10 Data Nodes  
✔ **Update Rate:** High churn identified (Stock)  
✔ **Load:** Black Friday peak considered  
✔ **Comparison:** Web vs Ecom scale distincts
