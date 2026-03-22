# Step 3 → Estimate Scale

## Goal
Estimate capacity for Enterprise BI

## Data Size

### Extracts (In-Memory)
- **Dataset:** 100 Million Rows.
- **Columns:** 10 Columns really needed.
- **Compression:** High (dictionary encoding). 100M rows * 10 cols * 4 bytes = 4 GB.
- **Capacity:** A 256GB RAM server can hold ~50 active datasets.

## Compute

### Query Compilations
- **Complexity:** Parsing SQL is cheap.
- **Rendering:** Server-side image generation (for Email PDF) is expensive.
- **Rate:** 1000 PDFs / hour. Needs dedicated workers.

## Concurrency

### Database Load
- **Scenario:** 1000 users open Dashboard. Logic triggers 5 queries per dashboard.
- **Impact:** 5000 concurrent queries sent to Data Warehouse.
- **Risk:** DW crashes / Queues.
- **Mitigation:** **Caching**. 80% Cache Hit Rate required. 1000 users -> 100 real queries.

## Bandwidth

### Data Transfer
- **Extracts:** Pulling 10GB Data from Cloud DW to On-Prem BI server?
- **Throughput:** 1 Gbps link saturated during nightly Refresh.

## Output Checklist

✔ **RAM:** In-Memory Dataset sizing estimate  
✔ **Load:** Impact of concurrency on underlying Data Warehouse  
✔ **Bottleneck:** PDF Generation CPU and Network Bandwidth for extracts  
✔ **Caching:** 80% Hit Rate assumption
