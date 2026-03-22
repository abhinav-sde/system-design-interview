# Step 4 → High Level Design (HLD)

## Goal
System architecture for Payment Processing

## Architecture Diagram

```
       ┌───────────────┐
       │ Merchant Srvr │
       └───────▲───────┘
               │ POST /charge
      ┌────────▼─────────┐
      │ API Gateway      │ ◄── Rate Limiting, Auth
      └────────┬─────────┘
               │
      ┌────────▼─────────┐      ┌───────────────┐
      │ Payment Service  │──────► Card Vault    │
      │ (Orchestrator)   │      │ (Token Store) │
      └────────┬─────────┘      └───────────────┘
               │
      ┌────────▼─────────┐      ┌───────────────┐
      │ State Machine    │      │ Risk Engine   │
      │ (Executor)       │◄─────┤ (Fraud Check) │
      └────────┬─────────┘      └───────────────┘
               │
      ┌────────┴──────────────┐
      ▼                       ▼
┌──────────────┐      ┌──────────────┐
│ DB (ACID)    │      │ Bank Gateway │ (External)
│ (Postgres)   │      │ (Adapter)    │
└──────────────┘      └──────┬───────┘
                             │
                      ┌──────▼───────┐
                      │ VISA / Chase │
                      └──────────────┘
```

## Component Breakdown

### 1. Payment Service (Stateful)
- **Role:** Coordinates the flow.
- **Idempotency:** Checks Redis `Key: ReqID`. If exists, return cached response.

### 2. Card Vault (PCI Zone)
- **Role:** The ONLY system that sees PAN (16 digits).
- **Function:**
  - In: `4111...`
  - Out: `tok_123`
  - Stores encrypted PAN in dedicated, hardened DB.

### 3. Risk Engine
- **Role:** Pre-flight check.
- **Response:** `Allow`, `Block`, or `Challenge` (3DSecure).

### 4. Bank Gateway (Adapter Pattern)
- **Role:** Abstraction layer.
- **Interface:** `IPaymentProvider`.
- **Implementations:** `VisaAdapter`, `ChaseAdapter`, `PayPalAdapter`.
- **Logic:** Translates internal `Charge` object to ISO 8583 message or Bank API XML.

## Data Flows

### Flow: Processing a Charge
1. **API** receives request with `Idempotency-Key: X`.
2. **Svc** checks Cache(X). Miss.
3. **Svc** starts DB Transaction: `INSERT INTO payments (status='CREATED')`.
4. **Svc** calls **Risk Engine**: `Pass`.
5. **Svc** calls **Bank Gateway**: `Authorize(100 USD)`.
6. **Bank** responds: `Approved, AuthCode: ABC`.
7. **Svc** updates DB: `UPDATE payments SET status='SUCCEEDED', remote_id='ABC'`.
8. **Svc** saves Response to Cache(X).
9. Returns JSON to Merchant.

## Output Checklist

✔ **Architecture:** Separation of Vault (Security) and Core Logic  
✔ **Pattern:** Adapter Pattern for Bank integration  
✔ **Flow:** Idempotency Check at entrance  
✔ **Risk:** Synchronous Fraud Check integration
