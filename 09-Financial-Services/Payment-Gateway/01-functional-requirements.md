# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Payment Gateway (like Stripe, PayPal, Razorpay)

## Core Use Cases

### Merchant Facing
- **Checkout:** Accept payments via Credit Card, UPI, etc.
- **Refunds:** Process partial or full refunds.
- **Settlements:** Receive money in bank account (Payouts) T+2 days later.
- **Dashboard:** View transaction history, success rates.

### System Facing
- **Routing:** Route transaction to appropriate Acquirer/Bank (Chase, Wells Fargo, VISA).
- **Reconciliation:** Match internal records with Bank statements.
- **Webhooks:** Notify merchant `payment.success`.

## Core Features (MVP)

✅ Payment Processing API (`/charge`)  
✅ Idempotency (Prevent double charge)  
✅ PCI-DSS Compliance (Tokenization)  
✅ Retry Logic (Smart Retries)  
✅ Ledger (Double Entry Accounting)  

## Optional Features (Nice-to-Have)

⭐ Subscription/Recurring Billing  
⭐ Fraud Detection (Velocity checks)  
⭐ Multi-Currency Support (FX)  
⭐ Payouts (Instant settlement)  

## Scope Boundaries

### In Scope
- The API gateway.
- Talking to Banks (Acquirers).
- Storing transaction state securely.

### Out of Scope
- Being a Bank (We don't hold funds, we just move them).
- Crypto payments.

## Example Clarification Questions

**Q1:** Latency?  
**A:** Banks are slow. 2-5 seconds is acceptable. Do not timeout the user.

**Q2:** Consistency?  
**A:** **Strong ACID**. We cannot lose money or charge twice. No "Eventual Consistency" for the Ledger.

**Q3:** Fraud?  
**A:** Build basic blocking (CVV check, AVS). Advanced ML is a separate subsystem, but we need the hook.

**Q4:** Scale?  
**A:** 10 Million Transactions/Day. 500 TPS avg. Peak 5000 TPS (Black Friday).

## User Workflows

### Workflow 1: One-Time Payment
```
User enters Card Details on Merchant Site.
Frontend tokenizes card with Gateway -> Returns `tok_123`.
Merchant Server calls `POST /charges { amount: 100, source: tok_123 }`.
Gateway validates -> Sends to Acquiring Bank.
Bank Returns `Success`.
Gateway updates DB.
Gateway sends Webhook to Merchant.
```

## Key Challenges specific to Payments
1.  **Idempotency:** Network timeouts cause retries. Must strictly ensure exactly-once processing.
2.  **External Reliability:** Banks fail often. Handling "Pending" states is the core job.
3.  **Security:** Managing PAN (Card numbers) requires specialized Vaults (PCI zones).

## Output Checklist

✔ **Consistency:** Strong ACID requirement  
✔ **Idempotency:** The single most important feature  
✔ **Security:** Tokenization/PCI scope defined  
✔ **Reliability:** Handling external bank failures
