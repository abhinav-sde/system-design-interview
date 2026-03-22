# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Messaging Platform

## Performance Requirements

### Latency
- **Message Delivery:** < 500ms (P99)
- **Media Upload:** < 2s for images
- **Presence Update:** < 1s
- **App Startup (Sync):** < 2s to load fresh messages

### Throughput
- **Messages:** 50 Billion sent/day (High Write)
- **Connections:** 10 Million concurrent WebSocket connections
- **Notifications:** Billions per day

## Scalability

### User Growth
- **Current:** 100M DAU
- **1 Year:** 500M DAU
- **Peak:** New Year's Eve (10x traffic spike resilience required)

### Connection Handling
- System must handle "Thundering Herd" (millions reconnecting after network outage).

## Availability

### Uptime Requirements
- **Target:** 99.99% (Communication utility)
- **Partition Tolerance:** Messages must eventually deliver if network partitions occur.
- **Offline Mode:** App must be functional (search/read) without internet.

## Consistency

### Message Ordering (Critical)
- Messages must appear in strict chronological order `(Msg 1 -> Msg 2)`.
- **Causal Consistency:** Reply to Msg A cannot appear before Msg A.

### State Consistency
- Read Receipts must synchronize across all user devices eventually.

## Security (Highest Priority)

### Encryption
- **E2EE:** Signal Protocol (Double Ratchet)
- **Server Knowledge:** Server should know metadata (who spoke to whom) but NOT content.
- **Perfect Forward Secrecy:** Leaking keys today shouldn't decrypt past messages.

### Privacy
- No user tracking for ad targeting based on message content.

## Reliability

### Delivery Guarantee
- **At-least-once:** Never lose a message.
- **Exactly-once:** Deduplication required (User shouldn't see same message twice).

### Battery Efficiency
- Minimize "Keep-Alive" ping frequency.
- Efficient usage of radio (batching background syncs).

## Low Bandwidth Protocol
- Use binary protocols (Protobuf/MQTT) instead of JSON/HTTP for minimal overhead.
- Critical for emerging markets.

## Output Checklist

✔ **Latency:** Strict real-time constraints  
✔ **Ordering:** Strict ordering requirement  
✔ **Security:** E2EE & Forward Secrecy  
✔ **Efficiency:** Battery & Bandwidth optimization  
✔ **Reliability:** Exactly-once delivery
