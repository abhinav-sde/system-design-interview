# Step 4 → High Level Design (HLD)

## Goal
System architecture for Real-time Messaging (WebSocket & storage focus)

## Architecture Diagram

```
┌────────────────────────────────────────────────────────┐
│                        CLIENTS                         │
│            Mobile App             Desktop App          │
└──────────────▲─────────────────────────▲───────────────┘
               │                         │
      WebSocket│(Persistent)             │HTTPS (Media Upload)
               │                         │
    ┌──────────▼──────────┐      ┌───────▼────────┐
    │  Chat Gateway       │      │   Media Svc    │
    │  (Connection Mgr)   │      │                │
    └──────────┬──▲───────┘      └───────┬────────┘
               │  │                      │
               │  │(Route to User B)     ▼
      Protocol │  │              ┌──────────────┐
      Buffers  │  │              │ Object Store │
               │  │              │    (S3)      │
    ┌──────────▼──┴───────┐      └──────────────┘
    │    Chat Service     │
    │  (Router/Logic)     │◄──────Group Mgr
    └──────────┬──┬───────┘
               │  │
               │  │ (If User B is Offline)
               │  ▼
        ┌──────▼──────┐          ┌──────────────┐
        │Offline Queue│          │  Group DB    │
        │  (HBase)    │          │ (Postgres)   │
        └─────────────┘          └──────────────┘
               │
               ▼
        ┌─────────────┐
        │ Notif Service│
        │ (APNS/FCM)   │
        └─────────────┘

    State Store (Redis)
    [User A -> Gateway 1]
    [User B -> Gateway 2]
```

## Component Breakdown

### 1. Chat Gateway (Connection Manager)
- **Role:** Holds persistent WebSocket / TCP connections.
- **Protocol:** MQTT or WebSocket over TLS.
- **State:** Does NOT process business logic. Just pipes bytes.
- **Scaling:** Stateful. Load balanced via Consistent Hashing or Sticky Sessions.

### 2. Session Store (Redis)
- **Role:** Global directory of "Where is User X connected?"
- **Data:** `User_ID -> Gateway_Server_IP`.
- **Latency:** Must be ultra-fast (every message needs lookup).

### 3. Chat Service (Router)
- **Role:** Brain of the operation.
- **Tasks:**
  1. Receive Msg from Gateway.
  2. Parse/Validate.
  3. Store in DB (for History/Sync).
  4. Lookup Recipient's Gateway (via Redis).
  5. Forward Msg to Recipient's Gateway.
  6. If Offline -> Store in Offline Queue.

### 4. Offline Queue / History DB
- **Technology:** HBase or Cassandra.
- **Reason:** Extreme write throughput; Need "Range Scan" (Get messages since Timestamp T).
- **Structure:** `mailbox_id` based partitioning.

### 5. Group Service
- **Role:** Manages Group Metadata (Who is in Group X?).
- **Flow:** When Msg sends to `Group_ID`, Group Svc returns `List<User_ID>`. Chat Service fan-outs message to all members.

### 6. Media Service
- **Role:** Handles heavy lifts (Image/Video).
- **Flow:**
  1. Upload Image -> Get URL.
  2. Send Text Message containing `Image_URL` via Chat Gateway.

## Data Flow Examples

### Flow: 1:1 Message (Both Online)
1. **User A** sends Msg to **Gateway 1**.
2. Gateway 1 forwards to **Chat Service**.
3. Chat Service persists to **History DB**.
4. Chat Service queries **Redis**: "Where is User B?".
   - *Result: Gateway 2*.
5. Chat Service forwards Msg to **Gateway 2**.
6. Gateway 2 pushes to **User B**.
7. **User B** sends ACK.
8. Flow repeats in reverse to deliver "Delivered" receipt to A.

### Flow: User B is Offline
1. Steps 1-3 same.
2. Chat Service queries Redis -> *Result: NULL (Offline)*.
3. Msg stored in **Offline Queue** (DB).
4. Chat Service triggers **Notification Service** -> Send Push.
5. ...Later... User B connects to Gateway 3.
6. Gateway 3 asks Chat Service "Any pending?"
7. Chat Service pulls from Offline Queue -> Delivers.

### Flow: Group Message
1. User A sends to `Group_ID`.
2. Chat Service asks **Group DB**: "Who is in this group?"
3. Returns: `[User B, User C, User D]`.
4. Chat Service iterates list:
   - User B (Online G2) -> Forward.
   - User C (Offline) -> Queue.
   - User D (Online G1) -> Forward.

## Output Checklist

✔ **State Management:** Session Store (Redis) separation from Gateway  
✔ **Protocols:** Efficiency focus (MQTT/WS)  
✔ **Flow:** Step-by-step routing logic  
✔ **Offline:** Queue handling strategy  
✔ **Group:** Fan-out logic described
