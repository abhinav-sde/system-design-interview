# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Collab Editing

## 1. Concurrency Algo: OT vs CRDT

### Option A: Operational Transformation (OT) - (Google Docs)
**Mechanism:** Server centralizes order. Transforms indices.
**Pros:** Lightweight (Just sending `pos: 5`). Mature.
**Cons:** Extremely complex transformation functions. Hard to implement P2P. Need Central Server.

### Option B: CRDT (Yjs/Automerge) - (Figma)
**Mechanism:** Unique IDs for every char. Commutative.
**Pros:** Distributed/P2P ready. Easy to merge.
**Cons:** **Memory Bloat**. "Hello" takes 5 bytes in string, but 100 bytes in CRDT Struct.
**Verdict:** For Text, OT is still king (Low bandwidth). For generic JSON/Objects, CRDT is winning.

## 2. Communication: WebSocket vs Long Polling

### Option A: HTTP Long Polling
**Pros:** Standard stateless servers.
**Cons:** Latency overhead. Header overhead.
**Verdict:** Too slow for real-time typing.

### Option B: WebSockets (Chosen)
**Pros:** Full duplex.
**Cons:** Load Balancing is hard (Sticky sessions needed).

## 3. Server Architecture: Stateful vs Stateless

### Option A: Stateless (Fetch from DB every Op)
**Pros:** Easy to scale.
**Cons:** Database melting. 10M Ops/sec to DB is impossible.

### Option B: Stateful (In-Memory Doc) - (Chosen)
**Pros:** Microsecond latency merging. No DB load for typing.
**Cons:** **Fragile**. If server crashes, need to recover from OpLog. Complex routing (Stickiness).

## 4. History: Full History vs Coalesced

### Option A: Save Every Keystroke
**Pros:** "Undo" anything.
**Cons:** Noise. "H" -> "He" -> "Hel" -> "Hell" -> "Hellp" -> "Hello". 6 entries for 1 word.

### Option B: Coalesced (Save intervals)
**Pros:** Clean history.
**Cons:** Granularity loss.
**Verdict:** Keep raw ops for undo-stack. Save coalesced snapshots for "Version History" UI.

## Output Checklist

✔ **Algo:** OT vs CRDT trade-off (Bandwidth vs Complexity)  
✔ **State:** Why Stateful servers are mandatory  
✔ **History:** Granularity tradeoffs  
✔ **Protocol:** WebSocket justification
