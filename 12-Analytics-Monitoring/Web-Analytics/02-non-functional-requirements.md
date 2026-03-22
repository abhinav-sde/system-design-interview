# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Mixpanel-like Service

## Performance Requirements

### Latency
- **Ingestion (API):** < 50ms. (Must not slow down the client website).
- **Processing Lag:** < 1 min (From Event happening to appearing in Dashboard).
- **Query (Dashboard):** < 3s for 95% of queries.

### Throughput
- **Ingestion:** 100,000 events/sec (Peak).
- **Reporting:** 50 concurrent complex queries.

## Scalability

### Database
- **Storage:** Massive. Petabytes of raw logs.
- **Pattern:** Columnar Storage (ClickHouse/Druid) mandatory for aggregation speed.
- **Partitioning:** Shard by `ProjectID` or `Time`.

## Availability

### Uptime
- **Target:** 99.9%.
- **Degradation:** If Processing pipeline stalls, Ingestion must KEEP accepting data (Buffer in Kafka). Dropping events is bad.

## Reliability

### Data Integrity
- **No Duplicates:** Generally desired, but "At Least Once" is often accepted for Analytics to speed up processing. Deduping 1B events is expensive.
- **Durability:** Do not lose raw data. (S3 backup).

## Efficiency

### Storage
- **Compression:** High compression (Delta/Run-Length) needed.
- **Rollups:** Pre-calculate daily totals to save read cost.

## Security

### Privacy
- **GDPR:** "Right to be Forgotten". Must be able to delete all events for `UserID: 123`.
- **IP Masking:** Anonymize IP addresses before storage.

## Output Checklist

✔ **Latency:** Strict Ingestion latency to protect client performance  
✔ **Storage:** Columnar DB necessity (ClickHouse)  
✔ **Privacy:** GDPR Deletion challenge in immutable logs  
✔ **Resilience:** Kafka buffering for pipeline durability
