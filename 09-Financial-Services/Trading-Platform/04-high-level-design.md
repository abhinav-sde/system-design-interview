# Step 4 → High Level Design (HLD)

## Goal
System architecture for Brokerage

## Architecture Diagram

```
       ┌───────────────┐
       │ User App      │
       └───────▲───────┘
               │ WS / Rest
      ┌────────▼─────────┐
      │ API Gateway      │
      └────────┬─────────┘
               │
      ┌────────┴───────────────────┐
      ▼                            ▼
┌──────────────┐          ┌────────────────┐
│ Order Mgr    │          │ Ticker Plant   │
│ (OMS)        │          │ (PubSub)       │
└─────┬────────┘          └───────▲────────┘
      │                           │
┌─────▼────────┐          ┌───────┴────────┐
│ Risk Check   │          │ Conflator      │
│ (Redis Cache)│          │ (Throttler)    │
└─────┬────────┘          └───────▲────────┘
      │                           │
┌─────▼────────┐          ┌───────┴────────┐
│ Exchange GW  │◄─────────┤ Exchange Feed  │
│ (FIX Proto)  │          │ (TCP/IP)       │
└─────┬────────┘          └────────────────┘
      │
┌─────▼────────┐
│ NASDAQ / NSE │
└──────────────┘
```

## Component Breakdown

### 1. Ticker Plant (Read Heavy)
- **Source:** Connects to Exchange TCP socket.
- **Processing:** Parses binary feed.
- **Conflation:** "Limit updates to 1 per 500ms".
- **Broadcast:** Pushes to Redis PubSub / Kafka.
- **Edge:** WebSocket servers subscribe to Redis and push to Clients.

### 2. Order Management System (OMS) (Write Critical)
- **Role:** Lifecycle of an order (Pending -> Open -> Executed).
- **DB:** High-performance SQL (Postgres).

### 3. Risk Management System (RMS)
- **Role:** Gatekeeper.
- **Latency:** Must be < 5ms.
- **Storage:** In-Memory Margin data. Using Database is too slow.

### 4. Exchange Gateway
- **Role:** Protocol Adapter.
- **Lang:** C++/Rust/Go (Low latency).
- **Protocol:** FIX (Financial Information Exchange).

## Data Flows

### Flow: Ticker Update
1. Exchange sends `AAPL: 150.00`.
2. Ticker Plant receives.
3. Conflator checks: "Did I send AAPL in last 500ms?".
4. If No: Publish to Redis Channel `tick:AAPL`.
5. Gateway Servers (100 nodes) receive msg.
6. Gateway sends to 1000 connected users watching AAPL.

### Flow: Order Execution
1. User: Buy AAPL.
2. OMS calls RMS.
3. RMS: `Balance -= Cost`. OK.
4. OMS creates Order `Pending`.
5. Exch GW sends to NASDAQ.
6. NASDAQ sends `Filled`.
7. OMS updates Order `Filled`.
8. Notification Svc alerts user.

## Output Checklist

✔ **Architecture:** Split between Market Data (Read) and OMS (Write)  
✔ **Speed:** RMS In-memory requirement  
✔ **Protocol:** FIX protocol mention  
✔ **Optimization:** Conflation layer logic
