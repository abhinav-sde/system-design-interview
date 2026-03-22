# Step 3 → Estimate Scale

## Goal
Estimate capacity for a Major Gateway

## Transaction Volume

### Daily Load
- **Transactions:** 10 Million / day.
- **TPS (Avg):** 10M / 86400 ≈ **115 TPS**.
- **TPS (Peak):** 20x multiplier (Flash sales) ≈ **2,300 TPS**.
- *Insight:* The TPS is low compared to Twitter/WhatsApp. The complexity is per-request cost.

## Storage Estimation

### Transaction Data
- **Row Size:** 2KB (Heavy metadata, address, risk score).
- **Daily:** 10M * 2KB = **20 GB/day**.
- **Yearly:** ~7 TB.
- **Retention:** 7-10 Years (Audit).
- **Total:** ~100 TB.
- *Strategy:* Hot DB (Postgres/Aurora) holds 6 months. Cold DB (Data Warehouse) holds rest.

## Throughput (Settlements)

### Batch Processing
- **Problem:** At midnight, we must calculate "How much to pay Merchant X?".
- **Volume:** Summing 100M records.
- **Window:** Must finish by 4 AM (Banking ACH cutoff).
- **Compute:** Spark/Hadoop cluster needed for Reconciliation.

## Operations

### Idempotency Keys
- **Key:** Cache `RequestId -> Response`.
- **TTL:** 24 hours.
- **Size:** 10M keys * 1KB = 10 GB RAM (Redis Cluster).

## Output Checklist

✔ **TPS:** ~2500 TPS peak (Database can handle this, but Locking is the bottleneck)  
✔ **Storage:** 7 TB/year (Moderate)  
✔ **Batch:** Reconciliation window constraints  
✔ **Cache:** Redis sizing for Idempotency keys
