# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for an APM System (like Datadog, New Relic, Prometheus)

## Core Use Cases

### Telemetry Types
- **Metrics:** "CPU Usage is 80%". (Aggregatable numbers).
- **Logs:** "Error: NullPointerException". (Text).
- **Traces:** "Request X took 200ms in Service A and 50ms in Service B". (Distributed Context).

### User Facing
- **Dashboard:** Visualize trends (Line charts, Heatmaps).
- **Alerting:** PagerDuty/Slack notification if Error Rate > 1%.
- **Debugging:** Drill down from Chart -> Trace -> Log.

## Core Features (MVP)

✅ Metric Ingestion (Timeseries DB)  
✅ Distributed Tracing (Span Collection)  
✅ Log Aggregation  
✅ Alert Engine  
✅ Dashboard Builder  

## Optional Features (Nice-to-Have)

⭐ Anomaly Detection (ML)  
⭐ RUM (Real User Monitoring - Browser perf)  
⭐ Service Map (Auto-discovery of dependencies)  

## Scope Boundaries

### In Scope
- The Backend System receiving data.
- The Agent (Sidecar) sending data.

### Out of Scope
- Code Profiling (Line-by-line CPU analysis).

## Example Clarification Questions

**Q1:** Pull or Push?  
**A:** **Hybrid**. Prometheus (Pull) is common for metrics. Logs/Traces are usually Push (Agent -> Collector). We will design a **Push-based** architecture (Datadog style) for scale.

**Q2:** Retention?  
**A:** Metrics: 15 months (Downsampled). Logs: 30 days (High cost). Traces: 7 days.

**Q3:** Real-time?  
**A:** < 10s latency for alerting.

**Q4:** Scale?  
**A:** 10,000 Servers. 1 Million Metrics/sec. 1 GB/sec Logs.

## User Workflows

### Workflow 1: Troubleshooting High Latency
```
Engineer gets Slack Alert: "StartLatency > 500ms".
Clicks Alert -> Opens Dashboard.
Sees spike in DB Response Time.
Clicks Spike -> Views Traces.
Finds specific Trace ID.
Views Waterfall: "Query: SELECT * FROM users took 4s".
Root Cause: Missing Index.
```

## Key Challenges specific to Observability
1.  **Volume:** Logs can be infinite during outages. Need Sampling.
2.  **Cardinality:** `latency_by_host` is fine. `latency_by_user_id` explodes the TSDB index.
3.  **Correlation:** Linking Logs to Traces (TraceID injection).

## Output Checklist

✔ **Signals:** The 3 Pillars (Metrics, Logs, Traces)  
✔ **Retention:** Different TTL policies per signal  
✔ **Ingestion:** Push model preference for SaaS APM  
✔ **Challenge:** High Cardinality explosion risk
