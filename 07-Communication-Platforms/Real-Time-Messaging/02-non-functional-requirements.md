# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for WhatsApp/Slack-like Service

## Performance Requirements

### Latency
- **Real-Time Delivery:** < 500ms (P99) for online users.
- **Send ACK:** < 100ms. I want to see "Sent" tick immediately.
- **Media Upload:** Depends on network, but non-blocking UI.

### Throughput
- **Message Rate:** 100B messages/day.
- **Peak:** New Year's Eve (5x traffic). System must load shed or scale to handle spikes.

## Scalability

### Connections
- **Concurrency:** Holding 100 Million simultaneous TCP open connections. This is the #1 Bottleneck (C1M / C10M problem).

### Storage
- **Volume:** Text is small, but 100B * 1KB = 100 TB/day text. Media is PB/day.
- **History:** Unlimited searchable history (Slack Enterprise).

## Availability

### Uptime
- **Target:** 99.99%.
- **Partition Tolerance:** "Local Mode". If server cut off, can still read cached messages.

## Reliability

### Delivery Guarantees
- **At-Least-Once:** Do not lose messages.
- **Ordering:** FIFO per chat.
- **Sync:** Multi-device (Phone + Laptop) must see same state.

## Efficiency

### Mobile Considerations
- **Battery:** Use Push Notifications (FCM/APNS) for background wakeups instead of keeping radio active 24/7.
- **Bandwidth:** Protobuf (Binary) messaging for small overhead.

## Security

### Privacy
- **E2EE:** Server cannot read content.
- **Forward Secrecy:** Leaking keys today shouldn't decrypt yesterday's messages.

## Output Checklist

✔ **C10k Problem:** Handling millions of open sockets identified as key NFR  
✔ **Delivery:** At-Least-Once + Ordering guarantees  
✔ **Mobile:** Battery constraints (FCM usage)  
✔ **Storage:** 100TB/day text storage scale
