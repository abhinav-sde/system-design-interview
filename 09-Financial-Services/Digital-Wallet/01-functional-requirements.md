# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Digital Wallet (like Paytm, Venmo, CashApp, Alipay)

## Core Use Cases

### User Facing
- **Add Money:** Top-up wallet from Bank/Card.
- **P2P Transfer:** Send money to friend (Phone Number/Username).
- **Pay Merchant:** Scan QR Code or Pay Online.
- **Withdraw:** Transfer balance back to Bank.
- **History:** View Passbook.

### System Facing
- **Ledger:** Maintain user balances.
- **Fraud Check:** Velocity limits (e.g., max $500/day).
- **Notifications:** SMS/Push on balance change.

## Core Features (MVP)

✅ Wallet Account Service (Balance Management)  
✅ Transaction Processor (Atomic Transfers)  
✅ User Directory (Phone -> UserID)  
✅ QR Code Generation/Scanning  
✅ Bank Integrations (Funding Source)  

## Optional Features (Nice-to-Have)

⭐ Split Bill  
⭐ Chat inside payment  
⭐ Rewards/Cashback  
⭐ Crypto support  

## Scope Boundaries

### In Scope
- Holding balances (Stored Value).
- Internal transfers (Off-chain / Off-bank) - Note: This is crucial. Internal transfers are virtually free and instant compared to Bank transfers.

### Out of Scope
- Credit Logic (Lending).
- Social Feed (Venmo Global feed).

## Example Clarification Questions

**Q1:** Latency for P2P?  
**A:** < 1s. This is the USP. Bank transfers take time, Wallet must be instant.

**Q2:** Consistency?  
**A:** Acidic. Strict ACID.

**Q3:** Limits?  
**A:** Wallet limit $10,000. Transaction limit $2,000.

**Q4:** Scale?  
**A:** 100M Users. 100M Transactions/Day (High volume because micropayments are common).

## User Workflows

### Workflow 1: P2P Transfer (A sends $50 to B)
```
User A selects User B. Enters $50.
Server checks A's Balance >= 50.
Server Debit A: -50.
Server Credit B: +50.
Notify A ("Sent") and B ("Received").
*Note: No interaction with external banks needed.*
```

### Workflow 2: Pay Merchant (QR)
```
User scans Merchant QR.
App decodes MerchantID.
User confirms $20.
Server transfers User -> Merchant.
Merchant receives Voice Notification ("Payment of $20 received").
```

## Key Challenges specific to Wallets
1.  **Concurrency:** User A clicks "Pay" twice rapidly. Or User A pays B and C simultaneously with only enough balance for one.
2.  **Hotspots:** Merchant Account receiving 10,000 payments/sec (Database locking issue).
3.  **Auditability:** Every cent must be accounted for.

## Output Checklist

✔ **Speed:** Internal transfers must be instant  
✔ **Hotspots:** Merchant wallet locking problem identified  
✔ **Integrity:** ACID Balance constraints  
✔ **Feature:** QR Code flow
