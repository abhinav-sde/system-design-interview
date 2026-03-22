# Step 3 → Estimate Scale

## Goal
Estimate capacity for Global Email Provider

## Storage Estimation

### Daily Ingest
- **Users:** 1 Billion.
- **Emails Received:** 10/day/user -> 10 Billion emails/day.
- **Size:**
  - Text: 20KB avg.
  - Attachment: 20% emails have 1MB.
  - Weighted Avg: ~220KB.
- **Total:** 10B * 220KB ≈ **2.2 PB/day**.
- **Yearly:** ~800 PB (Approaching Exabyte scale).

### Metadata (The Index)
- **Rows:** 10B rows/day.
- **Index:** Search Index size ≈ 30% of text content.

## Throughput

### SMTP Connections
- **QPS:** 10B / 86400 ≈ **115,000 requests/sec** (Ingress).
- **Spike:** Morning hours / Spammers. 3x peak.
- **Connections:** SMTP is slow. Server holds connection for seconds. Need massive fleet of MTA (Mail Transfer Agents).

## Search
- **Query Load:** 20% users search once a day. 200M searches/day.
- **Complexity:** Full Text Search is expensive. Need dedicated Search Cluster (Lucene/Elastic).

## Output Checklist

✔ **Storage:** 2.2 PB/day (Massive Blob storage)  
✔ **SMTP Load:** 100k+ QPS requires specialized MTA fleet  
✔ **Search:** Dedicated cluster needed for index  
✔ **Scale:** Exabyte class system
