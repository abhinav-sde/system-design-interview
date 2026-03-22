# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Wallet

## 1. Consistency: ACID vs Base

### Option A: Eventual Consistency (NoSQL)
**Pros:** Fast.
**Cons:** "Double Spend". User spends $50. Replicas haven't synced. Spends $50 again.
**Verdict:** **Unacceptable**. Must use ACID for Debits. (Merchant Credits can be batched/eventual).

## 2. Distributed Transactions: 2PC vs TC/C (Try-Confirm-Cancel)

### Option A: Two-Phase Commit (XA)
**Pros:** Database handles it.
**Cons:** Blocks locks. Not supported by many modern DBs/clouds efficiently.

### Option B: TCC (Application Level) - (Chosen)
**Pros:** Flexible.
**Steps:**
1. **Try:** Reserve $50 from User A (Status: Reserved).
2. **Confirm:** Add $50 to User B. Commit A.
3. **Cancel:** If B fails, Un-reserve A.

## 3. Database: Relational vs Ledger DB

### Option A: RDBMS (Postgres)
**Pros:** Proven. ACID.
**Cons:** You must build the "Ledger" logic yourself (Chains, hashes).

### Option B: QLDB (Amazon Quantum Ledger DB)
**Pros:** Cryptographically verifiable immutable log.
**Cons:** Vendor lock-in. Lower throughput than optimized Postgres.
**Verdict:** Big Tech builds custom Ledger on top of SQL/NoSQL (e.g., Uber's Gulfstream).

## 4. Money Precision: Float vs Integer

### Option A: Float
**Pros:** Easy.
**Cons:** `0.1 + 0.2 = 0.300000004`.
**Verdict:** **Never**. Always use Integers (Cents/Satoshis) or BigDecimal.

## Output Checklist

✔ **Consistency:** ACID Necessity for Debits  
✔ **Transaction:** TCC (Try-Confirm-Cancel) pattern justification  
✔ **DB:** QLDB vs RDBMS tradeoff  
✔ **Data Types:** Integer precision mandate
