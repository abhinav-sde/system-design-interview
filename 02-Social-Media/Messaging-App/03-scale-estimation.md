# Step 3 → Estimate Scale

## Goal
Estimate capacity for a WhatsApp-scale system

## User Traffic

### Active Users
- **DAU:** 500 Million
- **Concurrent Users:** 50 Million (10% of DAU connected at once)

### Message Volume
- **Avg messages/user:** 40 messages/day
- **Total Messages:** 500M * 40 = 20 Billion messages/day
- **RPS (Writes):** 20B / 86400 ≈ **231,000 msg/sec**
- **Peak RPS (10x):** ~2.3 Million msg/sec (NYE spike)

### Presence/Status Updates
- 40 status updates (online/typing/acks) per user
- Another ~200K RPS heartbeat traffic.

## Bandwidth Estimation

### Text Messages
- 20B * 100 bytes (avg) = 2 TB/day
- **Negligible bandwidth.**

### Media Messages (The Heavy Lifter)
- 10% messages are Media (2B/day)
- Avg size: 500 KB (Image/Audio)
- **Daily Storage:** 2B * 500KB = **1 PB/day**
- **Inbound Bandwidth:** 1PB / 86400 ≈ **11.5 GB/sec**
- **Outbound Bandwidth:** Multiplied by group size (Fan-out). Assuming avg 2 receivers: **23 GB/sec**.

## Storage Estimation (Persistent History)

### Chat History (Text)
- 2 TB/day
- **Annual:** 2 TB * 365 ≈ **730 TB/year**
- **Strategy:** Store only "Offline/Undelivered" messages (WhatsApp model) OR Store "Everything" (Telegram model).
- *Assume Telegram Model (Server History):* Needs massive distributed DB (Cassandra/HBase).

### Media Storage (S3)
- 1 PB/day
- **Annual:** ~365 PB/year
- **Cost:** Huge. Implement aggressive cleanup policies or user quota.

## Connection State Memory (RAM)

### WebSocket Sessions
- Each connection needs State in Server RAM (User ID -> Socket ID mapping)
- Metadata size: ~10 KB per connection envelope
- **Concurrent Users:** 50 Million
- **Total RAM:** 50M * 10KB = **500 GB RAM**
- **Check:** Manageable across 50-100 connection servers.

## Server Capacity

### Connection Servers (Gateway)
- Handle 1M concurrent connections per massive box (C10M problem optimization).
- Need **50 - 100 Gateway Servers**.

### Application Logic Servers
- Process 230K writes/sec.
- Need cluster of **200+ App Servers**.

## Summary Table

| Metric | Value | Constraint |
|--------|-------|------------|
| **Write RPS** | 231K/sec | High |
| **Concurrent Conns** | 50M | **Extremely High** |
| **Media Storage** | 365 PB/yr | **Extreme Cost** |
| **Bandwidth** | 23+ GB/sec | High |

## Output Checklist

✔ **RPS:** 230K/sec sustained  
✔ **Concurrency:** 50M active sockets explained  
✔ **Storage Differentiation:** Text (Low) vs Media (Massive)  
✔ **Server Sizing:** Gateway node estimation
