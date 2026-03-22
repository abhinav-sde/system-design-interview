# Step 3 → Estimate Scale

## Goal
Estimate capacity for WhatsApp (Global Scale)

## Traffic Estimation

### User Base
- **DAU:** 2 Billion.
- **Peak Concurrent Users:** 200 Million (Online right now).

### Messages
- **Avg:** 50 messages/user/day.
- **Total:** 100 Billion messages/day.
- **QPS (Avg):** 1.1 Million Msgs/sec.
- **QPS (Peak):** 5-10 Million Msgs/sec.

### Connection Table
- Each server holds 100k connections.
- **Servers Needed:** 200M / 100k = **2,000 Chat Servers** (Gateway Fleet).

## Bandwidth Estimation

### Text
- 1KB / msg.
- Ingress: 1.1M * 1KB ≈ **1 GB/s** (8 Gbps).
- Egress: 1 GB/s (1:1 chat) + Group fanout.

### Status/Presence
- Updating "Online" status every 30s.
- 200M users * 100 bytes = 20GB status data every 30s.
- *Insight:* Heavy heartbeat traffic. Optimization required (Only subscribe to active chat friends).

## Storage Estimation

### Message DB (Cassandra/HBase)
- 100 TB/day.
- 36.5 PB/year for text.
- **Structure:** Wide-Column Store. `ChatID` is partition key.

### Media (S3)
- 10% messages have media (1MB).
- 10B * 1MB = **10 PB/day**.
- *Cost:* Huge. Requires aggressive clean-up or compression.

## Output Checklist

✔ **Throughput:** 1M+ QPS write load  
✔ **Servers:** 2000+ Gateway servers just for TCP connections  
✔ **Storage:** 100TB/day text accumulation  
✔ **Type:** Heartbeat traffic identified as hidden scaler
