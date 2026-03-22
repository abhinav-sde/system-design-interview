# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Messaging App

## 1. Protocol: WebSocket vs Long Polling vs XMPP

### Option A: XMPP (Standard)
**Pros:** Standard, decentralized.
**Cons:** XML is verbose (bandwidth heavy). Not optimized for mobile battery.

### Option B: Long Polling (HTTP)
**Pros:** Works everywhere, easy to secure.
**Cons:** High latency, establishing connection overhead for every batch.

### Option C: WebSocket / MQTT (Chosen)
**Pros:** Persistent TCP, bidirectional, low header overhead. MQTT is great for battery.
**Cons:** Requires stateful server handling.
*Verdict:* **WebSocket + Protobuf** usually wins for custom performance needs (WhatsApp/Discord).

## 2. Message Ordering: Global vs Chat-Local

### Option A: Global Ordering (Kafka)
**Pros:** Total order of all events in system.
**Cons:** Partition processing bottleneck. Overkill.

### Option B: Chat-Local Ordering (Chosen)
**Pros:** We only care that "Chat A" is ordered. "Chat A" and "Chat B" order doesn't matter.
**Impl:** TimeUUIDs in Cassandra guarantee sort order per partition (Chat ID).

## 3. Delivery Semantics: At-Most-Once vs At-Least-Once

### Option A: At-Most-Once (Fire & Forget)
**Pros:** Fast.
**Cons:** Lost messages. Unacceptable for chat.

### Option B: At-Least-Once + Idempotency (Chosen)
**Pros:** Guaranteed delivery.
**Impl:**
1. Server keeps trying until Client sends ACK.
2. If Client receives duplicate (due to lost ACK), Client checks `msg_id` and discards duplicate.

## 4. Group Chat Implementation: Client-Side vs Server-Side Fan-out

### Option A: Client-Side (Client sends 50 msgs)
**Pros:** Server is dumb. E2EE simpler (pair-wise).
**Cons:** Kills User's bandwidth/battery for large groups.

### Option B: Server-Side (Chosen)
**Pros:** Client sends 1 msg, Server clones it 50 times. Efficient for Sender.
**Cons:** Server load. E2EE complexity (Sender / Server-Side Fan-out needs "Sender Keys" for groups).

## 5. Storage: Chat History Persistence

### Option A: Ephemeral (Snapchat style)
**Pros:** High privacy, low storage cost.
**Cons:** Bad UX for continuity.

### Option B: Device-Only (Signal/Early WhatsApp)
**Pros:** Privacy, low server cost.
**Cons:** Lose phone = Lose chat. No multi-device sync without phone being on.

### Option C: Cloud Sync (Telegram/Messenger) - (Chosen)
**Pros:** Seamless multi-device.
**Cons:** Massive storage costs ($$$). Privacy concern (unless fully E2EE encrypted blob).

## 6. Notification: Push vs Pull

**Decision:** Hybrid
- **App Foreground:** WebSocket PUSH (Instant).
- **App Backround/Killed:** OS Push Notification (FCM/APNS). Reliable wakeup mechanism.

## Output Checklist

✔ **Protocol:** Custom binary over XMPP  
✔ **Delivery:** At-least-once with client dedup  
✔ **Groups:** Server-side fan-out optimization  
✔ **Storage:** Cloud sync tradeoffs analyzed  
✔ **Notification:** Foreground vs Background strategy
