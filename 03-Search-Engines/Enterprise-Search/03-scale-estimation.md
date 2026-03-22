# Step 3 → Estimate Scale

## Goal
Estimate capacity for a SaaS Enterprise Search (e.g., Glean, elastic workplace)

## Tenant Scale (Multi-Tenancy)

- **Total Tenants:** 10,000 Companies.
- **Small Tenant:** 10K docs.
- **Large Tenant:** 10M docs (Enterprise).
- **Total Documents:** ~50 Billion (Across all tenants).

## Storage Estimation

### Document Size
- Enterprise docs are text heavy (PDFs, Emails).
- **Avg Text Size:** 50 KB (Larger than ecommerce, smaller than full web pages).
- **Metadata + ACLs:** 5 KB (User lists can be large).
- **Total Raw:** 50B * 55KB ≈ **2.7 PB**.
- **Index Size:** ~30% of raw ≈ **1 PB**.

### Activity Logs (Audit)
- **Queries:** 5M DAU * 10 searches = 50M searches/day.
- **Log Size:** 50M * 1KB = 50 GB/day.
- **Retention:** 7 years (Legal). Big data analytics required here.

## Throughput

### Query QPS
- Corporate usage is business hours (9-5). Peaks are narrower.
- **QPS:** ~5,000 QPS global average.
- **Peak:** ~20,000 QPS.
- Relatively low load compared to B2C Web Search.

### Ingestion Throughput (The Bottleneck)
- **Initial Sync:** Huge burst when onboarding new company (10M docs).
- **Incremental Sync:** 1% change daily.
- 50B docs * 1% = 500M docs/day updated.
- **Ingest Rate:** 500M / 86400 ≈ **5,800 docs/sec**.

## Infrastructure

### Indexing Workers
- Need to parse PDF/OCR. High CPU.
- **OCR:** ~1 sec per page.
- Need auto-scaling worker pool for ingestion bursts.

### Search Cluster
- **Sharding:** Tenant Routing.
  - Large tenants -> Dedicated Shards.
  - Small tenants -> Shared Shards with `tenant_id` routing.
- **RAM:** Caching ACL filters is RAM intensive.

## Summary Table

| Metric | Value | Constraint |
|--------|-------|------------|
| **Total Docs** | 50 Billion | High Storage |
| **Ingest Rate** | 6K docs/sec | OCR/Parsing CPU Load |
| **QPS** | 20K (Peak) | Moderate |
| **ACL Size** | Variable | Complex Filtering |

## Output Checklist

✔ **Data Volume:** 1PB scale defined  
✔ **Ingestion:** Identified as CPU bottleneck (OCR/Parsing)  
✔ **QPS:** Lower than web search  
✔ **Multi-tenancy:** Routing strategy introduced
