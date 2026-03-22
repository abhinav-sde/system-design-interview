# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for C2C Marketplace

## 1. Geo-Search: Database vs Elasticsearch

### Option A: PostGIS (PostgreSQL)
**Pros:**
- ACID consistency (Listing immediately searchable)
- Simple stack (No extra service)

**Cons:**
- Hard to scale for millions of queries
- Complex text ranking + Geo is slow

### Option B: Elasticsearch (Chosen)
**Pros:**
- Optimized for " Text + Geo + Filters"
- Scale horizontally (Sharding)
- Better relevance scoring

**Cons:**
- Eventual consistency (Listing appears after 1-2s lag)
- Synchronization complexity (DB -> ES)

**Verdict:** Elasticsearch for **Read/Search**, DB for **Write/Storage**. The 2s delay is acceptable for a marketplace.

## 2. Chat Storage: SQL vs NoSQL

### Option A: SQL (MySQL/Postgres)
**Pros:**
- Relational integrity (User <-> Message)
- Familiar query language

**Cons:**
- Insert performance hits wall at high scale
- Archiving old chats is painful (table bloat)

### Option B: Wide-Column NoSQL (Cassandra/Scylla) - (Chosen)
**Pros:**
- Writes scale linearly (Log-structured merge tree)
- Time-series data model fits chat perfectly
- Cluster support for massive data

**Cons:**
- No complex queries (e.g., "Search text in all chats") requires search index
- Eventual consistency quirks

**Verdict:** Cassandra is the industry standard (Discord/WhatsApp use similar) for write-heavy chat logs.

## 3. Communication: Polling vs WebSocket

### Option A: Short Polling
**Pros:** Stateless, simple HTTP.
**Cons:** High battery usage, server load, latency.

### Option B: WebSocket (Chosen)
**Pros:** Real-time bi-directional, efficient.
**Cons:** Stateful servers, load balancing complexity (sticky sessions or redis backing).

**Verdict:** WebSocket for active chats. Fallback to Push Notifications when app is backgrounded.

## 4. Image Hosting: Direct S3 vs Proxied

### Option A: Proxy through API
`App -> API Server -> S3`
**Pros:** Easy auth control, validation before upload.
**Cons:** Burns server CPU/Bandwidth, slow for user.

### Option B: Presigned URLs (Chosen)
`App -> API (Get Token) -> Direct S3 Upload`
**Pros:** Offloads bandwidth to S3, faster upload.
**Cons:** Need async validation (upload -> trigger scan -> delete if bad).

**Verdict:** Presigned URLs key for scaling image uploads.

## 5. Trust Score: Calculating in Real-time vs Batch

### Option A: Real-time Calculation
**Pros:** Immediate feedback on bad behavior.
**Cons:** Expensive Join queries (Ratings + Cancellations + Reports).

### Option B: Batch/Lambda (Chosen)
**Pros:** Compute score daily or on triggers. Store simple Integer in User Table.
**Cons:** Score lag.

**Verdict:** Hybrid. Critical flags (fraud) trigger immediate block. Reputation scores update async.

## 6. Location Precision: Exact vs Fuzzed

### Decision: Privacy Fuzzing
Never return exact lat/long of a User's home.
- **Store:** Exact location.
- **Return:** Random point within 500m radius OR simple "City, Zip" center.
- **Tradeoff:** Safety > Navigation precision.

## Output Checklist

✔ **Geo-Search:** ELK preferred over SQL  
✔ **Chat Storage:** Cassandra verified for write scale  
✔ **Real-time:** WS chosen over Polling  
✔ **Uploads:** Presigned URLs for bandwidth offload  
✔ **Privacy:** Location fuzzing strategy
