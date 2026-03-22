# Step 4 → High Level Design (HLD)

## Goal
System architecture for Chat App

## Architecture Diagram

```
       ┌───────────────┐
       │ Mobile User A │
       └───────▲───────┘
               │ WebSocket
      ┌────────▼──────────────────────────────┐
      │ Chat Gateway (Stateful/Ephemeral)     │
      │ (Holds TCP Connection)                │
      └──────┬─────────┬──────────────────────┘
             │         │
    ┌────────▼──┐   ┌──▼──────────────┐   ┌──────────────┐
    │ Service   │   │ Session Svc     │   │ Push Notif   │
    │ Discovery │   │ (Redis/Zookeeper│   │ Service      │
    └───────────┘   │  User->Gateway) │   │ (FCM/APNS)   │
                    └─────────────────┘   └──────▲───────┘
                             │                   │
                    ┌────────▼────────┐          │
                    │ Message Router  │──────────┘
                    │ (Kafka/MQ)      │
                    └────────┬────────┘
                             │
     ┌───────────────────────┼─────────────────────────┐
     ▼                       ▼                         ▼
┌──────────────┐      ┌──────────────┐        ┌────────────────┐
│ Chat Service │      │ Group Service│        │ Presence Svc   │
│ (Persistence)│      │ (Memberships)│        │ (Redis)        │
└────┬─────────┘      └──────┬───────┘        └────────────────┘
     │                       │
┌────▼─────────┐      ┌──────▼───────┐
│ Msg DB       │      │ Group DB     │
│ (Cassandra)  │      │ (MySQL)      │
└──────────────┘      └──────────────┘
```

## Component Breakdown

### 1. Chat Gateway (The Front Door)
- **Role:** Maintains persistent WebSocket/TCP connection.
- **Stateful:** Knows "User A is connected to socket #492".
- **Protocol:** XMPP, MQTT, or Custom WebSocket.

### 2. Session Service (The Phonebook)
- **Role:** Maps `UserID` -> `GatewayID`.
- **Logic:** When A wants to msg B:
  1. Router asks Session Svc: "Where is B?"
  2. Answer: "Gateway-52".
  3. Router forwards msg to Gateway-52.

### 3. Chat Service (The Brain)
- **Role:** Persists message, assigns Sequence ID.
- **Ordering:** Generates monotonically increasing ID (Snowflake or Hybrid Logic Clock).

### 4. Group Service
- **Role:** Managing members.
- **Logic:** Fan-out. If sending to Group G (Members A, B, C):
  - Expand G -> [A, B, C].
  - Send 3 copies to Message Router.

## Data Flows

### Flow: Sending a Message (1:1)
1. **User A** sends msg `M` to Gateway.
2. Gateway sends to **Chat Service**.
3. **Chat Service** saves to Cassandra.
4. **Chat Service** asks Session Svc: "Is User B online?"
   - **Yes:** Get Gateway IP. Push `M` to Gateway -> User B.
   - **No:** Push to **Push Notification Service**.

## Output Checklist

✔ **Architecture:** Stateful Gateway vs Stateless Services separation  
✔ **Discovery:** Session Service for routing messages to correct socket  
✔ **Fan-out:** Group Service logic for expanding recipients  
✔ **Offline:** Push Notification fallback path
