# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Sessionization and Counting

## 1. Sessionization (The Hard Part)

**Definition:** A "Session" ends after 30 minutes of inactivity.
**Streaming Problem:** How do we know it ended?
- **Approach:** Sliding Window in Flink? Expensive state.
- **Client Side:** SDK generates `SessionID`. Stored in Cookie. Renew cookie timestamp on every hit.
  - **Pros:** Zero server state.
  - **Cons:** If user clears cookies, new session starts. (Acceptable for Web Analytics).

## 2. Counting Unique Users (HyperLogLog)

**Query:** `COUNT(DISTINCT UserID)`.
- **Exact:** Requires HashSet of 100M IDs. Slow. Large RAM.
- **Approximate:** HyperLogLog (HLL).
  - **Size:** 12KB constant size.
  - **Error:** ~1%.
  - **Function:** `PFADD(set, userId)`. `PFCOUNT(set)`.
  - **Storage:** Store HLL sketches in DB if pre-aggregating.

## 3. Storage Schema (ClickHouse)

```sql
CREATE TABLE events (
    ProjectID UInt32,
    Timestamp DateTime Codec(Delta, LZ4),
    EventName String,
    UserID UInt64,
    Properties Map(String, String) -- JSON properties
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(Timestamp)
ORDER BY (ProjectID, Timestamp); -- Primary Key
```
**Why Ordered by ProjectID?**
- Queries always filter by `ProjectID`.
- Data for one customer is physically adjacent on disk. Fast seek.

## 4. Handling High Cardinality (Pre-Aggregation)

If Customer queries "Sales by SKU" often:
- **Materialized Views:**
  ```sql
  CREATE MATERIALIZED VIEW daily_sales
  ENGINE = SummingMergeTree()
  AS SELECT ProjectID, toStartOfDay(Timestamp), SKU, sum(Amount)
  FROM events GROUP BY ProjectID, Time, SKU;
  ```
- ClickHouse auto-updates this view on ingestion. Queries hit the view (Tiny) instead of raw logs (Huge).

## Output Checklist

✔ **State:** Client-side Session ID generation rationale  
✔ **Algorithm:** HyperLogLog for efficient unique counting  
✔ **Schema:** ClickHouse MergeTree optimization with ProjectID sorting  
✔ **Optimization:** Materialized Views for auto-aggregation
