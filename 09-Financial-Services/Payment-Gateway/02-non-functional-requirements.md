# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Stripe-like Service

## Performance Requirements

### Latency
- **API Response:** < 500ms (Internal processing).
- **Total Time:** < 5s (Dependent on Bank).
- **Idempotency Check:** < 10ms.

### Throughput
- **TPS:** 5,000 TPS peak.
- **Batch:** Settlement jobs process millions of rows nightly.

## Scalability

### Database
- **Horizontal Scaling:** Payment tables grow indefinitely.
- **Partitioning:** Shard by `MerchantID`? No, creates hotspots. Shard by `TransactionID` or `Time`.

## Availability

### Uptime
- **Target:** 99.999% (5 9s). If Stripe is down, the internet economy stops.
- **Strategy:** Multi-Region Active-Active is hard for ACID. Usually Active-Passive with fast failover.

## Reliability

### Accuracy (Zero Errors)
- **Floating Point Math:** BANNED. Use Integers (Cents) or `Decimal` types.
- **Data Integrity:** Foreign Keys enforced.

### Resilience
- **Circuit Breakers:** If "Bank A" is down, fail fast or route to "Bank B" (if possible).
- **Queueing:** Buffer requests during spikes? No, synchronous feedback preferred for payments.

## Security

### PCI-DSS (Level 1)
- **Tokenization:** Never write `4111-2222-3333-4444` to application logs or main DB.
- **Encryption:** AES-256 for data at rest. HSM (Hardware Security Module) for keys.
- **Audit Logs:** Immutable log of who accessed what payment data.

## Efficiency

### Cost
- **Transaction Cost:** Every CPU cycle adds to overhead. Margin is thin (2.9% + 30c).
- **Storage:** Cold storage for 7-year audit logs.

## Output Checklist

✔ **Precision:** No Floating Point math mandate  
✔ **Uptime:** 99.999% Critical infrastructure rating  
✔ **Security:** HSM and Tokenization isolation  
✔ **Resilience:** Circuit breakers for external dependencies
