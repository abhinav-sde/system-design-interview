# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Operational Transformation (OT)

## The Concurrency Problem

Starting Text: "CAT"

**User A:** `Insert(1, "H")` -> intended "CHAT"
**User B:** `Delete(2)` ["T"] -> intended "CA"

If naive application:
- A then B: "CHAT" -> Delete(2) "A" -> "CH T" (Wrong)
- B then A: "CA" -> Insert(1, "H") -> "CHA" (Correct?)

**Operational Transformation (OT)** requires a `Transform(Op_B, Op_A)` function.
If Op_B comes *after* Op_A, we must shift Op_B's index.

```python
def transform(op1, op2):
    if op1.type == INSERT and op2.type == INSERT:
        if op1.pos < op2.pos:
            # Op1 happened before Op2's cursor.
            # Op2 must shift right by 1.
            op2.pos += 1
    # ... handle Delete/Replace cases
    return op1, op2
```

## System Components

### 1. Client Side (State Machine)
Client tracks operations in 3 states:
- **Synchronized:** Client == Server.
- **Awaiting Ack:** Sent Op, waiting for Server confirm.
- **Pending:** User typed more execution while waiting.

### 2. Server Side (Central Authority)
Server imposes **Total Ordering**.
- Server Version: 10
- Receives Op from Client (Base Version: 10). -> Apply. Ver: 11.
- Receives Op from Client (Base Version: 10). -> **Rebase/Transform** against Ver 11. -> Apply. Ver 12.

## Data Storage Schema

**Document Snapshots:**
```json
{
  "_id": "doc_123",
  "content": "Hello World...",
  "version": 150
}
```

**Operation Log:**
```sql
CREATE TABLE ops_log (
    doc_id UUID,
    version INT,
    op_data JSONB, -- {pos: 5, char: "a"}
    user_id UUID,
    PRIMARY KEY (doc_id, version)
);
```

## CRDT (Alternative: Conflict-free Replicated Data Types)
Google Docs uses OT. Figma/Modern apps use CRDTs.
**Algorithm:** **RGA** or **Yjs**.
- Give every character a unique ID: `(UserA, 01)`, `(UserB, 02)`.
- Sort by IDs. No "Transform" needed.
- **Tradeoff:** Larger memory footprint (Metadata per character). OT is lighter for plain text.

## Output Checklist

✔ **Algorithm:** OT Transform function explained  
✔ **States:** Client sync state machine  
✔ **Schema:** Append-only Log vs Snapshot  
✔ **Alternatives:** CRDT mention comparison
