# Step 3 → Estimate Scale

## Goal
Estimate capacity for Paytm/Alipay

## Traffic Estimation

### Transactions
- **Users:** 100 Million.
- **Txn/User:** 1 per day avg.
- **Total:** 100M Txn/day.
- **TPS (Avg):** 1,150 TPS.
- **TPS (Peak):** 50x (Lunch time / Festival). **50,000 TPS**.

## Storage Estimation

### Ledger
- **Transaction Entry:** 200 Bytes.
- **Daily:** 100M * 200B = **20 GB/day**.
- **Yearly:** 7.3 TB.
- **Sharding:** 7TB fits in one big DB, but IOPS (Writes) will kill it. Sharding is for Throughput, not Storage.
- **Shards:** If 1 DB handles 2000 write TPS, we need 25 Shards.

## Merchant Hotspots
- **Scenario:** Starbucks Wallet receives 500 payments/sec.
- **Lock Contention:** `UPDATE accounts SET balance = balance + 5 WHERE id=Starbucks`.
- **Database Lock:** Row lock takes 1ms. Max 1000 updates/sec sequential.
- **Problem:** Can't scale beyond 1000 TPS per merchant.
- **Solution:** Batching or Splitting.

## Output Checklist

✔ **Writes:** 50k TPS Peak (Requires sharding)  
✔ **Storage:** 7TB/year (Manageable)  
✔ **Bottleneck:** The "Single Row Hotspot" problem identified  
✔ **Sharding:** 25+ Shards required for IOPS
