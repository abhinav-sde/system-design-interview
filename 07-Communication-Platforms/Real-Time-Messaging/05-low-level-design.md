# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Message Ordering and Group Fan-out

## Message Ordering Model

**Problem:** Clock skew. Server A says 12:00:01, Server B says 12:00:00.
**Solution:** **Sequence IDs per Chat**.
- Each 1:1 chat or Group has a `counter`.
- **Cassandra Table:**
```sql
CREATE TABLE messages (
    chat_id UUID,
    seq_id BIGINT, -- Monotonic
    sender_id UUID,
    content TEXT,
    created_at TIMESTAMP,
    PRIMARY KEY (chat_id, seq_id)
) WITH CLUSTERING ORDER BY (seq_id DESC);
```
- **Generation:** Uses Redis `INCR` or logical clocks if strict ordering is vital. For WhatsApp, usually `timestamp + machine_id` (Snowflake) is enough because exact ordering of concurrent msgs matters less than causal ordering.

## Group Chat Fan-out Strategies

### Option 1: Server-Side Fan-out (Small Groups)
*Used by WhatsApp (Groups < 256)*
1. User A sends 1 msg to Server.
2. Server looks up 255 member IDs.
3. Server loops and pushes 255 messages to Gateways.
**Pros:** Client bandwidth saved (1 upload).
**Cons:** Server load spike.

### Option 2: Client-Side Fan-out (P2P / Very old logic)
*Not used anymore.* User A uploads 255 times. Bad for battery.

### Option 3: Channel/PubSub (Huge Groups - Discord/Slack)
*Used for channels with 100k members.*
1. User A publishes to `Channel_X` topic in Kafka/Redis PubSub.
2. Online members are subscribed to `Channel_X`.
3. Gateway receives 1 msg, fans out to all local sockets subscribed.

## Presence System (Heartbeats)
**Naive:** Client sends "I'm here" every 5s. 2B users -> DDoS.
**Optimization:**
- **Active Only:** Only send "Online" updates to friends *who are currently looking at your chat*.
- **Lease:** "I am online for 2 mins". If no renew, expire.
- **Snapshot:** Valid "Last Seen" is stored in Redis.

## Offline Message Queue
**Structure:**
- Redis List: `offline_queue:{user_id}` -> `[MsgID_1, MsgID_2]`.
- When user connects: Pop list -> Fetch details from Cassandra -> Push everything -> Clear list.

## Output Checklist

✔ **Ordering:** Clustering Key in Cassandra for chat history  
✔ **Fan-out:** Server-side iteration for WhatsApp scale groups  
✔ **Presence:** Optimization to avoid heartbeat storms  
✔ **Offline:** Redis Queue pattern for disconnected users
