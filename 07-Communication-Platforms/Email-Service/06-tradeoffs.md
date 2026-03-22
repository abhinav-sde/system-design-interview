# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Email

## 1. Protocol: Custom HTTP vs Standard IMAP/POP

### Option A: Standard Only (IMAP)
**Pros:** Compatible with Apple Mail, Outlook.
**Cons:** IMAP is stateful, expensive to scale, hard to optimize for web.

### Option B: Custom API (JSON) - (Chosen for Web)
**Pros:** Fast, optimized for React/Angular frontend. Stateless.
**Cons:** Only works for our own app.
**Verdict:** Build Custom API for Web/Mobile App. Run separate IMAP Gateway for legacy clients.

## 2. Consistency: Active-Active vs Active-Passive

### Option A: Active-Passive (Master-Slave)
**Pros:** Simple consistency.
**Cons:** Failover time. Storage waste.

### Option B: Active-Active (Multi-Master) - (Chosen)
**Pros:** High availability.
**Cons:** Conflict resolution.
**Scenario:** User deletes email on Phone (US Server) and Laptop (EU Server) at same time.
**Resolution:** "Delete wins" or CRDT. Email is naturally amenable to "Union" merger (If I view on A, and delete on B, resulting state is Deleted/Viewed).

## 3. Spam Filtering: Sync vs Async

### Option A: Synchronous (During SMTP Transaction)
**Pros:** We can reply "550 Spam" to the sender. Sender knows it failed.
**Cons:** Holds connection open longer. Consumes resources.

### Option B: Asynchronous (After Accepted)
**Pros:** Fast SMTP handshake.
**Cons:** If we detect spam later, we can't tell the sender (Backscatter / Silent Drop).
**Verdict:** Hybrid. Fast checks Sync. ML checks Async (move to Junk folder).

## 4. Search: Index Body vs Index Headers Only

### Option A: Headers Only
**Pros:** Tiny index. Fast.
**Cons:** User can't search "contract details" inside body. Bad UX.

### Option B: Full Text - (Chosen)
**Pros:** Great UX.
**Cons:** Expensive index storage.
**Optimization:** Only index the first 10KB of body? (Common optimization).

## Output Checklist

✔ **API:** Custom JSON vs IMAP trade-offs  
✔ **Availability:** Active-Active consistency for mailbox state  
✔ **Spam:** Sync vs Async rejection implications  
✔ **Search:** Full text indexing costs
