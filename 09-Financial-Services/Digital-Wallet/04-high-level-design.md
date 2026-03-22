# Step 4 → High Level Design (HLD)

## Goal
System architecture for Wallet System

## Architecture Diagram

```
       ┌───────────────┐
       │ User App      │
       └───────▲───────┘
               │
      ┌────────▼─────────┐
      │ Wallet API       │
      │ (Orchestrator)   │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐      ┌───────────────┐
      │ Transaction Svc  │──────► Profile Svc   │
      │ (Coordinator)    │      │ (KYC/Auth)    │
      └────────┬─────────┘      └───────────────┘
               │
      ┌────────▼─────────┐
      │ Ledger DB        │ ◄── Sharded MySQL/Postgres
      │ (Shard 1..N)     │
      └────────┬─────────┘
               │
      ┌────────┴──────────────┐
      ▼                       ▼
┌──────────────┐      ┌──────────────┐
│ Notification │      │ Analytics    │
│ Service      │      │ (Spark)      │
└──────────────┘      └──────────────┘
```

## Component Breakdown

### 1. Wallet API
- **Role:** Auth, Rate Limiting, Request Validation.

### 2. Transaction Service (The Core)
- **Role:** Executes the transfer.
- **Two-Phase Transfer:**
  1. Deduct from User A (Shard 1).
  2. Add to User B (Shard 2).
- **Consistency:** Needs Distributed Transaction (2PC) or Saga.

### 3. Ledger DB (Sharded)
- **Schema:**
  - `Accounts` (ID, Balance, Hash).
  - `Transactions` (From, To, Amt, Status).
- **Partitioning:** Hash(UserID) % N.

## Data Flows

### Flow: P2P Transfer (Cross-Shard)
User A (Shard 1) sends to User B (Shard 2).
*Strategy: Saga Pattern*
1. **Txn Svc** creates Transaction Record "Pending".
2. **Txn Svc** calls Shard 1: `UPDATE accounts SET val=val-10 WHERE user=A`. (Local Txn).
3. **Txn Svc** calls Shard 2: `UPDATE accounts SET val=val+10 WHERE user=B`. (Local Txn).
4. If Shard 2 fails? -> **Compensate**: Refund A on Shard 1.

## Output Checklist

✔ **Architecture:** Sharded Database design  
✔ **Logic:** Cross-shard transaction handling rationale  
✔ **Services:** Separation of Transaction vs Profile logic  
✔ **Flow:** Saga pattern usage for balance transfer
