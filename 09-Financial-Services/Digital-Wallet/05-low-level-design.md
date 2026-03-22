# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Hotspot Handling and Double Entry

## 1. Handling Merchant Hotspots (High Concurrency)

**Problem:** 10,000 users pay "Starbucks". Row lock on Starbucks Balance throttles throughput.

**Solution: In-Memory Buffering + Batching**
Instead of updating DB immediately:
1. Write transaction to **Kafka**.
2. **Consumer** reads batch of 100 payments to Starbucks.
3. Aggregates: `+10, +5, +20... = +5000 total`.
4. Updates DB *once*: `UPDATE accounts SET bal = bal + 5000`.
- **Latency:** Increased slightly (Eventual consistency for Merchant view). Merchant sees "Processing" -> "Confirmed" after 500ms.
- **Durability:** Kafka ensures non-loss.

**Alternative: Splitting**
- Create 10 "Starbucks Shadow Accounts" (`SB_1`, `SB_2`...).
- Randomly route payment to one shadow account.
- Read Balance = Sum(Shadows).

## 2. Double Entry Schema (Immutable Ledger)

Never use `UPDATE balance`. Use Append-Only Logs.

```sql
CREATE TABLE transaction_log (
    txn_id UUID,
    entry_id INT, -- 1=Debit, 2=Credit
    account_id UUID,
    amount BIGINT, -- Positive or Negative
    created_at TIMESTAMP
);

-- Derived Balance View
SELECT sum(amount) FROM transaction_log WHERE account_id = 'UserA';
```

**Optimization:** Snapshots.
- Calculating `Sum()` from T=0 is slow.
- Table `balance_snapshot`: stores balance at midnight.
- Current Balance = Snapshot + Sum(Logs since midnight).

## 3. QR Code Standard (EMVCo / UPI)

**Payload:** `upi://pay?pa=merchant@bank&pn=Starbucks&am=20.00`
- **Dynamic QR:** Unique string per txn (Includes amount).
- **Static QR:** Just merchant ID. User enters amount.
- **Security:** Signed QR (Verify merchant name).

## Output Checklist

✔ **Hotspots:** Batching via Kafka or Shadow Accounts solutions  
✔ **Schema:** Append-Only Ledger model with Snapshots  
✔ **QR:** Dynamic vs Static payload structure  
✔ **Integrity:** Avoiding direct updates for auditability
