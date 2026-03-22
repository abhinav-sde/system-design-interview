# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Web Analytics

## 1. Counting: Exact vs Approximate

### Option A: Exact (COUNT DISTINCT)
**Pros:** Accurate.
**Cons:** RAM heavy. Cannot scale to 1B users in real-time.
**Verdict:** **Count Unique: Approximate (HyperLogLog)**. 1% error is fine for "1M visitors". **Count Revenue: Exact**.

## 2. Processing: Batch vs Stream

### Option A: Batch (Hadoop/Spark Daily)
**Pros:** Cheap. Easy re-processing.
**Cons:** Dashboard is always 24h old.
**Verdict:** **Stream (Kappa)**. Business needs Real-time data. But we back up raw data to S3 for Batch re-processing if needed.

## 3. Storage: Key-Value vs Columnar

### Option A: Key-Value (Cassandra/Dynamo)
**Pros:** Fast writes.
**Cons:** Slow Aggregation (`SUM(x)` requires reading all rows).
**Verdict:** **Columnar (ClickHouse)**. Aggregations traverse only specific columns. 100x faster for Analytics.

## 4. Client Logic: Server-Side vs Client-Side

### Option A: Server-Side (Log Parsing)
**Pros:** Accurate. No AdBlock.
**Cons:** No "Interaction" data (Mouse clicks, Scroll depth).
**Verdict:** **Client-Side JS SDK**. Richer data, even if AdBlock blocks 10-20% of users.

## Output Checklist

✔ **Accuracy:** HyperLogLog tradeoff acceptance  
✔ **Latency:** Real-time Kappa architecture over Batch  
✔ **DB:** Columnar database superiority for OLAP  
✔ **Collection:** Client-side SDK necessity for interaction tracking
