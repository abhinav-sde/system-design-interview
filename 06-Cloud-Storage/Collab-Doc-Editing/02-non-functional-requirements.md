# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Google Docs-like Service

## Performance Requirements

### Latency
- **Local Echo:** 0ms. (Text appears instantly when I type, before server ack).
- **Remote Sync:** < 100ms ideally. < 300ms acceptable.
- **Snapshot Save:** Async (Background).

### Bandwidth
- **Optimization:** Send *Operations* (10 bytes), not *Full Documents* (10 MB).
- **Protocol:** WebSocket (Persistent bi-directional).

## Scalability

### Concurrency
- **Per Document:** ~100 active writers. Beyond this, UI becomes unusable (too many cursors).
- **Total:** 1M concurrent documents open globally.

### Discovery
- **Session Stickiness:** All users of `Doc_123` must connect to the SAME server instance (for easy OT memory management).

## Availability

### Uptime
- **Target:** 99.99%.
- **Partition Tolerance:** Offline editing is a must (Tunnel/Airplane).

## Reliability

### Data Integrity
- **Convergence:** Mathematically guaranteed that Client A and Client B arrive at same text.
- **Durability:** Save OpLog to disk so we can reconstruct state if Server RAM crashes.

## Consistency

### Model
- **Strong Eventual Consistency (SEC):** Replicas converge without synchronization when they receive the same update methods.

## Security

### Access Control
- **Granularity:** Document Level (Read/Write/Comment).
- **Token:** WebSocket connection auth.

## Output Checklist

✔ **Latency:** 0ms Local Echo (Optimistic UI)  
✔ **Protocol:** WebSocket for small message efficiency  
✔ **Stickiness:** Requirement to route users to same server  
✔ **Convergence:** Mathematical guarantee of state sync
