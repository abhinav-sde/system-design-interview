# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for File Sync

## 1. Block Size: Small (4KB) vs Large (4MB)

### Option A: Small Blocks (4KB)
**Pros:** Excellent Dedup (high probability of matching).
**Cons:** massive Metadata table (Billions of rows). Millions of requests to S3.

### Option B: Large Blocks (4MB) - (Chosen by Dropbox)
**Pros:** Metadata Database is manageable. S3 IO is efficient.
**Cons:** Dedup ratio is lower.
**Verdict:** 4MB is the industry sweet spot.

## 2. Deduplication: Client-Side vs Server-Side

### Option A: Client-Side Dedup
*Mechanism:* Client sends Hash. Server says "Got it". Client skips upload.
**Pros:** Saves User Bandwidth! (Fast sync). Saves Server Bandwidth.
**Cons:** **Privacy Leak**. (Known as "Oracle Attack"). If I check for hash `H(illegal_file)`, and server says "Yes", I know someone else has it.

### Option B: Server-Side Dedup - (Chosen)
*Mechanism:* Upload everything. Server calculates hash and dedups storage.
**Pros:** Secure.
**Cons:** Wastes bandwidth.
*Hybrid:* Client-side dedup only for *blocks owned by same user*. Global dedup happens implicitly at storage layer.

## 3. Metadata Database: SQL vs NoSQL

### Option A: SQL (MySQL/Postgres)
**Pros:** ACID (Moving a folder is atomic). Relational integrity.
**Cons:** Scaling to Trillions of rows requires manual sharding.

### Option B: NoSQL (DynamoDB/Cassandra)
**Pros:** Infinite scale.
**Cons:** Flattened hierarchy. "Move Folder" is $O(N)$ operation (Rewrite all children), or requires complex "Pointer" logic.
**Verdict:** Dropbox built "Edgestore" (Custom Distributed DB) on top of RocksDB. Most interviews accept **Sharded MySQL (Vitess)**.

## 4. Sync Notification: Polling vs Long Polling

### Option A: Periodic Polling (every 5m)
**Pros:** Stateless server.
**Cons:** High latency. User B waits 5 mins to see file.

### Option B: Long Polling / WebSocket (Chosen)
**Pros:** Instant (<1s) sync.
**Cons:** Maintains 500M open connections.
**Optimization:** Use dedicated "Notification Servers" separate from API servers.

## Output Checklist

✔ **Block Size:** 4MB tradeoff rationale  
✔ **Dedup:** Privacy implications of Client-side dedup  
✔ **Database:** Why ACID (SQL) is preferred for file Systems  
✔ **Notification:** WebSocket necessity for instant sync
