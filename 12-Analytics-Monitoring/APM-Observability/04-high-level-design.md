# Step 4 → High Level Design (HLD)

## Goal
System architecture for Datadog-like Platform

## Architecture Diagram

```
       ┌───────────────┐
       │ App Servers   │
       │ (Sidecar Agt) │
       └───────▲───────┘
               │ Push (gRPC/HTTP)
      ┌────────▼─────────┐
      │ Gateway / LB     │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐       ┌───────────────┐
      │ Kafka (Buffer)   │──────►│ Alert Engine  │
      └────────┬─────────┘       │ (Real-time)   │
               │                 └───────────────┘
      ┌────────┴───────────────────────────┐
      ▼                                    ▼
┌──────────────┐                 ┌────────────────┐
│ Metrics Workr│                 │ Log/Trace Wrkr │
└─────┬────────┘                 └───────┬────────┘
      │                                  │
┌─────▼────────┐                 ┌───────▼────────┐
│ TSDB         │                 │ Search DB      │
│ (Prom/VM)    │                 │ (Elastic/Loki) │
└──────────────┘                 └────────────────┘
```

## Component Breakdown

### 1. The Agent (Sidecar)
- **Role:** Collection.
- **Tasks:** Scrapes `localhost:9090/metrics`. Tails `/var/log/app.log`.
- **Optimization:** Buffers and Batches sending.

### 2. Kafka (The Shock Absorber)
- **Role:** Decoupling.
- **Topics:** `metrics-topic`, `logs-topic`, `traces-topic`.

### 3. Alert Engine (Stream Processor)
- **Role:** "Check if CPU > 90%".
- **Source:** Reads directly from Kafka (Low latency). Does NOT wait for DB insert.

### 4. TSDB (Time Series DB)
- **Role:** Store Metrics.
- **Structure:** `Key: cpu_usage{host=web1}`, `Value: [(t1, 90), (t2, 91)]`.

## Data Flows

### Flow: Log Ingestion
1. Agent tails file. Detects new line.
2. Sends batch to Gateway.
3. Gateway pushes to Kafka `logs`.
4. Log Worker reads Kafka.
5. Indexes fields (Level, Service). Writes to S3/Loki.

### Flow: Query Dashboard
1. User selects "Last 1 Hour".
2. UI calls Query Service.
3. Query Svc fetches parallel chunks from TSDB.
4. Returns JSON for Graph.

## Output Checklist

✔ **Architecture:** Separation of Signals (Metrics vs Logs)  
✔ **Alerting:** Stream-based alerting from Kafka (Before DB)  
✔ **Agent:** Sidecar pattern for local collection  
✔ **Buffer:** Kafka necessity for burst protection
