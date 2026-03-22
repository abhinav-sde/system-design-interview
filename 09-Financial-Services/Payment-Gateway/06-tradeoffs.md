# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Payments

## 1. Database: SQL (ACID) vs NoSQL

### Option A: NoSQL (DynamoDB/Cassandra)
**Pros:** Infinite scale.
**Cons:** **No ACID Transactions**. Handling `UPDATE balance = balance + 10` concurrently is dangerous without strong locking.
**Verdict:** **SQL (Postgres/MySQL)** is mandatory for the Core Ledger. Use NoSQL for historical transaction search *only*.

## 2. Distributed Transactions: 2PC vs Sagas (Orchestration)

### Option A: Two-Phase Commit (2PC)
**Pros:** Strong consistency across services.
**Cons:** Holds locks. Slow. Single point of failure (Coordinator).

### Option B: Saga Pattern (State Machine) - (Chosen)
**Pros:** Scalable. No long locks.
**Cons:** Complexity. Need "Compensating Transactions" (Undo).
**Example:**
1. Charge Card (Success).
2. Add to Ledger (Fail).
3. **Compensation:** Refund Card.

## 3. Asynchronous vs Synchronous Processing

### Option A: Fully Async (Queue based)
*User clicks pay -> "We are processing" -> Webhook later.*
**Pros:** High throughput. Smoothes bursts.
**Cons:** Bad UX. Users want to know "Did it work?" immediately.

### Option B: Synchronous (Wait for Bank) - (Chosen)
**Pros:** Interactive UX.
**Cons:** Threads blocked waiting for Chase/Visa (3-5s).
**Mitigation:** Aggressive timeouts and scaling Web Tier.

## 4. Encryption: Disk vs Application Level

### Option A: Disk Encryption (AWS EBS)
**Pros:** Transparent.
**Cons:** If hacker gets root access to DB process, they read clear text.

### Option B: Application Level (Column Encrypt) - (Chosen for PCI)
**Pros:** DB Admin cannot read Credit Card numbers.
**Cons:** Cannot query/index search encrypted columns.
**Verdict:** Mandatory for Vault.

## Output Checklist

✔ **DB:** Why SQL is non-negotiable for Ledgers  
✔ **Sagas:** Managing distributed failures via Compensating Transactions  
✔ **Process:** Synchronous UX justification  
✔ **Security:** App-level encryption vs Disk encryption
