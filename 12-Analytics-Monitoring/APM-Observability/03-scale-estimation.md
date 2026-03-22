# Step 3 → Estimate Scale

## Goal
Estimate capacity for Monitoring 10k Hosts

## Metrics Estimation

### Volume
- **Hosts:** 10,000.
- **Metrics/Host:** 1,000 (CPU, Mem, Disk, Net, App metrics).
- **Frequency:** Every 10 seconds.
- **Points/Sec:** 10k * 1k / 10 = **1 Million DPS** (Data Points per Sec).

### Storage (Compressed)
- **Size:** 2 bytes/point (Gorilla).
- **Daily:** 1M * 86400 * 2 = 172 GB.
- **Yearly:** 60 TB (Without downsampling).
- **With Rollups (1h):** ~5 TB. Fits easily.

## Logs Estimation

### Volume
- **Throughput:** 1 KB/sec per host (Average).
- **Total:** 10 MB/sec = **1 TB / day**.
- **Retention:** 30 days = 30 TB.
- **Index:** Full Text Search Index is big (30-50% of raw size). ~10 TB Elastic/Lucene Index.

## Traces Estimation

### Sampling
- **Theory:** Capture 100% traces? Costly. 99% are "Success 200 OK".
- **Practice:** Head-based Sampling (Keep 1%). Tail-based Sampling (Keep ONLY Errors + Slow traces).
- **Stored:** 1% of traffic.

## Compute

### Ingestion
- **Load Balancers:** Handle the 1M request flood.
- **Kafka:** Buffer the bursts.

## Output Checklist

✔ **TSDB:** 1M DPS scale fits in modern TSDBs  
✔ **Logs:** 1 TB/day requires specialized Log Storage (Loki/Elastic)  
✔ **Sampling:** Necessity of Trace sampling  
✔ **Index:** Cost of Full Text Index vs Label Index
