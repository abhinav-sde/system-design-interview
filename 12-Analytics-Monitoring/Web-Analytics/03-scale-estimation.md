# Step 3 → Estimate Scale

## Goal
Estimate capacity for a SaaS Analytics Platform

## Traffic Estimation

### Ingestion
- **Daily Events:** 1 Billion.
- **Peak TPS:** ~20,000 TPS (Average). Peak 50,000 TPS.
- **Payload:** 1KB per event (Headers + JSON body).
- **Bandwidth:** 50,000 * 1KB = 50 MB/sec Ingress.

## Storage Estimation

### Raw Data
- **Daily:** 1B * 1KB = 1 TB.
- **Compression:** Parquet/ORC achieves 10:1 ratio.
- **Stored Daily:** 100 GB.
- **Yearly:** 36 TB.
- **Retention:** Keep Raw for 1 year. Keep Aggregates forever.

### Aggregates
- **Size:** ~1% of raw data.
- **Yearly:** 360 GB.

## Compute Estimation

### Query Load
- **Scans:** Scanning 1 month of data (3 TB uncompressed) takes time.
- **Nodes:** Need cluster of OLAP nodes (e.g., 20 ClickHouse nodes) to parallelize scans.

## High Cardinality
- **URLs:** If users have `/search?q=random_string`, we store millions of unique URL strings. Dictionary encoding grows large.

## Output Checklist

✔ **Volume:** 1B events/day ingestion profile  
✔ **Compression:** 10:1 ratio assumption for columnar formats  
✔ **Storage:** 36 TB/year raw retention strategy  
✔ **Bandwidth:** 50 MB/s ingestion stream
