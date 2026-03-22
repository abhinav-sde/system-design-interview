# Step 4 → High Level Design (HLD)

## Goal
System architecture for Event Ingestion and Query

## Architecture Diagram

```
       ┌───────────────┐
       │ Browser / Mobile SDK │
       └───────▲───────┘
               │ HTTPS (POST /collect)
      ┌────────▼─────────┐
      │ Collection Svc   │ ◄── Geo-DNS, Load Balancer
      │ (Nginx)          │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐       ┌───────────────┐
      │ Kafka Broker     │──────►│ S3 Bucket     │
      │ (Raw Stream)     │       │ (Data Lake)   │
      └────────┬─────────┘       └───────────────┘
               │ Consumer Group
      ┌────────▼─────────┐
      │ Stream Processor │ ◄── Sessionization / Enrichment
      │ (Flink/Spark)    │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐
      │ OLAP Database    │ ◄── ClickHouse / Druid
      │ (Column Store)   │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐
      │ Dashboard API    │
      └──────────────────┘
```

## Component Breakdown

### 1. Collection Service
- **Role:** Dumb pipe.
- **Logic:** Validate JSON. Add Server Timestamp. Add GeoIP info.
- **Output:** Push to Kafka Topic `raw_events`.
- **Response:** `200 OK` (Fast).

### 2. Stream Processor (Flink)
- **Role:** ETL (Extract, Transform, Load).
- **Tasks:**
  - **Flatten:** Extract keys (`browser`, `os`).
  - **Enrich:** User Agent parsing (`Chrome 90`).
  - **Sessionize:** Assign `SessionID` based on `UserID` + 30m inactivity window.

### 3. OLAP Database (ClickHouse)
- **Role:** Fast Aggregation.
- **Schema:** Wide table (`timestamp`, `schema_id`, `col1`, `col2`...).
- **Optimization:** MergeTree engine (Sorts data on disk).

### 4. Data Lake (S3)
- **Role:** Archive.
- **Format:** Parquet.
- **Use:** Re-play events if OLAP corrupts. Run ML jobs.

## Data Flows

### Flow: Ingestion
1. SDK sends JSON.
2. Collector pushes to Kafka.
3. Flink reads Kafka, adds `City: New York`.
4. Flink batches 10k events.
5. Flink inserts batch to ClickHouse.

### Flow: Query "Visitors by City"
1. User loads Dashboard.
2. API generates SQL: `SELECT City, COUNT(DISTINCT UserID) FROM events WHO user_id == 123 GROUP BY City`.
3. ClickHouse executes over partitioned files.
4. Returns result.

## Output Checklist

✔ **Architecture:** Kappa Architecture (Stream First)  
✔ **Components:** Flink for Sessionization, ClickHouse for Query  
✔ **Storage:** S3 as source of truth (Data Lake)  
✔ **Flow:** Async ingestion pipeline
