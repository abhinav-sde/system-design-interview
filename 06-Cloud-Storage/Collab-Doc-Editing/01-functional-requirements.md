# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Real-time Collaborative Editor (like Google Docs, Notion, Etherpad)

## Core Use Cases

### User Facing
- **Editing:** Type text, format (Bold/Italic), Insert images.
- **Collaboration:** Multiple users editing same doc at same time.
- **Presence:** See where other users' cursors are.
- **History:** "See changes" (Revision History).

### System Facing
- **Conflict Resolution:** Handle concurrent edits without locking.
- **Persistence:** Save state to DB periodically.

## Core Features (MVP)

✅ Real-time Text Synchronization (OT/CRDT)  
✅ Presence/Cursor Tracking  
✅ Document Storage (JSON/Snapshot)  
✅ Offline Support (Edit now, sync later)  
✅ Access Control (View/Edit/Comment)  

## Optional Features (Nice-to-Have)

⭐ Comments/Threads  
⭐ Change Suggestions (Track Changes)  
⭐ Export to PDF/Word  
⭐ Formula support (Spreadsheets - Huge complexity add)  

## Scope Boundaries

### In Scope
- Text documents.
- Concurrency (~50 users per doc).
- Low latency sync.

### Out of Scope
- Spreadsheets (Google Sheets) - Cell calculation graph is a different problem.
- Video conferencing inside doc.

## Example Clarification Questions

**Q1:** Latency?  
**A:** < 200ms. If I type "A", you should see "A" almost instantly.

**Q2:** Consistency?  
**A:** Eventual Consistency (Convergence). We must all end up with the same document content eventually.

**Q3:** Scale?  
**A:** 100M Daily Users. But usually only 10 users per document active. Extreme case: 500 users (Corporate All-Hands notes).

**Q4:** Conflict Strategy?  
**A:** Last Write Wins is BAD for text (Overwrites words). Need merging logic (OT or CRDT).

## User Workflows

### Workflow 1: Typing (Collaborative)
```
User A types "Hello" at Index 0.
Server receives op: Insert(0, "Hello").
Server broadcasts to User B.
User B sees "Hello".
```

### Workflow 2: Concurrent Edit (Collision)
```
User A types "X" at Index 0.
User B types "Y" at Index 0 (Same time).
Server accepts A. Transforms B's op to Index 1.
Result: "XY" (Both preserved).
```

## Key Challenges specific to Collab Editing
1.  **Concurrency:** The "Double Spend" problem of text.
2.  **Order Preservation:** Causal ordering matters.
3.  **Latency:** Network delay ruins the illusion of real-time.

## Output Checklist

✔ **Real-time:** Low latency requirement  
✔ **Concurrency:** Conflict resolution (OT/CRDT) identified as core  
✔ **Ordering:** Causal ordering requirement  
✔ **Scale:** Document-level concurrency limits
