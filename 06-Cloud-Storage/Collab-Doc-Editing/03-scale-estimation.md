# Step 3 → Estimate Scale

## Goal
Estimate capacity for Google Docs

## Traffic Estimation

### Active Documents
- **DAU:** 50 Million.
- **Concurrent Users:** 5 Million.
- **Active Docs:** 2 Million (Avg 2.5 users/doc).

### Throughput (Operations)
- **Typing Speed:** Avg 5 chars/sec = 5 ops/sec per user.
- **Burst:** Deleting a paragraph = 1 op.
- **Total Ops:** 5M users * 2 ops/s (avg) = **10 Million Ops/sec**.
- *Insight:* Massive Ingress of tiny packets. Very chatty protocol.

## Bandwidth

### WebSocket Messages
- **Op Payload:** `{"pos": 10, "insert": "a"}` ≈ 50 Bytes.
- **Throughput:** 10M * 50B = 500 MB/s.
- **Networking:** High PPS (Packets Per Second) is the bottleneck, not Bandwidth size.

## Storage Estimation

### Snapshot vs OpLog
- **Document Size:** 100KB avg text.
- **OpLog:** Can grow infinite.
- **Strategy:** Save Snapshot every 100 ops. Archive old logs.
- **Total Data:** 2M docs * 100KB = **200 GB hot set**. (Fits in RAM Cluster).

## Compute

### Session Servers
- **Memory:** Need to hold "Active Document State" in RAM.
- **Capacity:** If 1 server has 64GB RAM. Can hold ~500k active docs.
- **Fleet:** 10-20 robust servers can handle the active load (Logic is CPU light, RAM heavy).

## Output Checklist

✔ **Ops/Sec:** 10M Ops/sec (High PPS challenge)  
✔ **Memory:** 200GB Hot Set (RAM feasible)  
✔ **Strategy:** Snapshotting to manage OpLog growth  
✔ **Concurrency:** 5M concurrent socket connections
