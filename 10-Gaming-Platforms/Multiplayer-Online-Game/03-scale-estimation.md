# Step 3 → Estimate Scale

## Goal
Estimate capacity for Fortnite/PUBG

## Traffic Estimation

### Users
- **CCU:** 1 Million concurrent players.
- **Match Size:** 100 Players (Battle Royale).
- **Active Matches:** 1M / 100 = **10,000 Matches**.

## Compute Estimation

### Game Servers
- **Capacity:** 1 vCPU covers 1 Match (Physics is heavy).
- **Requirement:** 10,000 vCPUs.
- **Fleet:** 500 Bare Metal Servers (each with 64 cores).
- *Cost:* Expensive. Needs auto-scaling (Scale down at night).

## Bandwidth Estimation

### Per Match
- **In:** 100 players * 1 KB/packet * 30 pkts/sec = 3 MB/sec.
- **Out:** 100 players * 5 KB/snapshot * 30 pkts/sec = 15 MB/sec.
- **Total:** ~20 MB/sec per match.

### Global Aggregate
- 10,000 Matches * 20 MB/s = **200 GB/sec**.
- **Ingress/Egress:** Massive UDP flood. DDOS protection is tricky because traffic *looks* like DDOS.

## State Size

### Match State
- **Objects:** 100 Players + 1000 Loot items + Vehicles.
- **Snapshot:** ~100KB binary blob.
- **Memory:** Tiny (RAM is not the bottleneck, CPU/Bandwidth is).

## Output Checklist

✔ **Compute:** 10,000 vCPUs required (Heavy compute)  
✔ **Bandwidth:** 200 GB/s UDP traffic (High egress cost)  
✔ **Scaling:** Daily curve (Peak at 8PM, trough at 4AM) - Autoscale essential  
✔ **Packet Rate:** millions of PPS
