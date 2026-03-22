# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Zerodha-like Service

## Performance Requirements

### Latency
- **Ticker Broadcast:** < 200ms from Exchange to User screen.
- **Order Placement:** < 1s (Round trip to Exchange).
- **RMS Check:** < 10ms (Must be in-memory).

### Throughput
- **Orders:** 10,000 Orders/sec at Open.
- **Ticks:** 100,000 Ticks/sec (Market Data).

## Scalability

### Connections
- **WebSockets:** 1 Million concurrent open connections.
- **Broadcast:** Multicast pattern needed.

## Availability

### Uptime
- **Target:** 99.99% during Market Hours.
- **Maintenance:** Do upgrades on Weekends. No downtime allowed M-F 9-4.

## Reliability

### Data Integrity
- **Deduplication:** Never place the same order twice at Exchange.
- **Audit:** Immutable log of every click and execution.

## Efficiency

### Protocol
- **Binary:** JSON is too slow/heavy for Ticks. Use **Protobuf** or **FIX** (Financial Information eXchange) protocol.

## Security

### Authentication
- **2FA:** Mandatory for trading.
- **Encryption:** TLS 1.3.

## Output Checklist

✔ **Protocol:** Usage of Binary protocols (Protobuf/FIX) for speed  
✔ **Latency:** < 200ms Ticker requirement  
✔ **Availability:** Critical importance of Market Hours uptime  
✔ **Throughput:** Separation of Order TPS vs Ticker TPS
