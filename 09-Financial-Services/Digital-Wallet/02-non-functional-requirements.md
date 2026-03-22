# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Venmo-like Service

## Performance Requirements

### Latency
- **P2P Transfer:** < 200ms (Internal DB update).
- **Balance Check:** < 50ms.
- **Add Money:** 3-5s (Depends on Bank).

### Throughput
- **TPS:** 50,000 TPS peak (Wallets process more txn than Gateways because of micropayments).
- **Merchant Hotspot:** Single account must handle 1000 credits/sec.

## Scalability

### Database
- **Size:** Ledger grows fast. 100M txn/day = 36B txn/year.
- **Sharding:** Mandatory. Shard by `UserID`.

## Availability

### Uptime
- **Target:** 99.99%.
- **Offline:** QR Code generation works offline. Scanning requires network.

## Reliability

### Consistency
- **Balance Invariant:** sum(All User Balances) + Escrow Account Balance == Total Cash in Bank.
- **Durability:** Zero data loss. Sync replication (Paxos/Raft).

## Efficiency

### Cost
- **Transaction Cost:** Minimal. Internal DB updates are cheap.
- **Hot Wallet:** Caching balance in Redis? Risky. Better to read from DB replica or use specialized in-memory DB (VoltDB).

## Security

### Compliance
- **KYC (Know Your Customer):** Identity verification before enabling wallet.
- **2FA:** For large transactions.
- **Encryption:** Data at rest.

## Output Checklist

✔ **TPS:** 50k TPS (High throughput system)  
✔ **Consistency:** Zero-sum invariant defined  
✔ **Partitioning:** Sharding by UserID necessity  
✔ **Security:** KYC integration requirements
