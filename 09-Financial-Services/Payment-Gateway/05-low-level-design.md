# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Idempotency and Distributed Locking

## 1. Idempotency Implementation

**Challenge:** preventing "Double Charge" when client retries on timeout.
**Key:** `Idempotency-Key` header (UUID).

**DB Schema:**
```sql
CREATE TABLE idempotency_keys (
    key VARCHAR(64) PRIMARY KEY,
    user_id UUID,
    created_at TIMESTAMP,
    response_payload JSONB, -- The cached 200 OK
    locked_until TIMESTAMP -- For in-progress requests
);
```

**Algorithm:**
1. Incoming Req `Key=K`.
2. `BEGIN TRANSACTION`.
3. `SELECT * FROM idempotency_keys WHERE key=K FOR UPDATE`. (Row Lock).
4. If row exists:
   - If `response_payload` is NOT NULL -> Return it immediately (Previous success).
   - If `locked_until > NOW()` -> Return 409 Conflict (Request in progress, don't retry yet).
   - If `locked_until < NOW()` -> Previous attempt crashed? Retry or Fail.
5. If row missing:
   - `INSERT INTO idempotency_keys VALUES (K, ..., locked_until=NOW()+30s)`.
   - Perform Payment Logic.
   - `UPDATE idempotency_keys SET response_payload=...`.
6. `COMMIT`.

## 2. Double Entry Ledger

**Concept:** Money is never "Just Updated". It is moved.
**Equation:** `Assets = Liabilities + Equity`.

**Schema:**
```sql
CREATE TABLE ledger_entries (
    id UUID PRIMARY KEY,
    transaction_type VARCHAR, -- 'PAYMENT', 'REFUND'
    amount BIGINT, -- Cents
    currency VARCHAR(3)
);

CREATE TABLE ledger_lines (
    entry_id UUID,
    account_id UUID,
    direction VARCHAR, -- 'DEBIT', 'CREDIT'
    amount BIGINT
);
```

**Example: Charging User $100**
- Entry: "Charge #123"
- Line 1: `Account: User_Card` | `Credit: $100` (Liability increases? No, User pays).
- Line 2: `Account: Merchant_Balance` | `Credit: $97` (Liability to Merchant).
- Line 3: `Account: Stripe_Revenue` | `Credit: $3` (Revenue).
- Line 4: `Account: Bank_Settlement` | `Debit: $100` (Asset).
- **Sum(Credit) == Sum(Debit)**.

## 3. Secure Card Locker (Tokenization)

1. Client sends PAN to Tokenizer Service.
2. Tokenizer generates UUID implementation `tok_abc`.
3. Encrypts PAN with `AES-GCM` using Key verified by HSM.
4. Stores `tok_abc -> Encrypted_PAN`.
5. Payment Service only ever sees `tok_abc`.
6. Only at the very last millisecond, the **Bank Gateway** sends `tok_abc` to Tokenizer, gets PAN, and sends via TLS to Visa.

## Output Checklist

✔ **Idempotency:** Row-level locking strategy (`FOR UPDATE`)  
✔ **Ledger:** Double-entry schema detailed  
✔ **Security:** Tokenization flow for PAN protection  
✔ **Schema:** Explicit `locked_until` field for handling concurrency
