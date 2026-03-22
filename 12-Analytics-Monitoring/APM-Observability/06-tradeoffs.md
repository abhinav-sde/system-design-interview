# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Observability

## 1. Sampling: Head vs Tail

### Option A: Head Sampling (Random 1%)
**Pros:** Cheap. Stateless.
**Cons:** Misses outliers/errors.
**Verdict:** **Head Sampling** for generic traffic. **Tail Sampling** for critical services (if budget allows).

## 2. Metric Backend: Push vs Pull

### Option A: Pull (Prometheus)
**Pros:** Easy to start. Service Discovery.
**Cons:** Hard to scale globally (Central server pulling from 10k agents). Firewall issues.

### Option B: Push (Datadog/Cortex) - (Chosen)
**Pros:** Agents push to Load Balancer. Easy global scale.
**Cons:** DDOS risk.
**Verdict:** **Push** for SaaS / Enterprise scale.

## 3. Log Storage: Indexed vs Label-Only

### Option A: Full Index (Elasticsearch)
**Pros:** Search `body contains "substring"`.
**Cons:** Expensive (Index size == Raw size). Huge RAM.

### Option B: Label Index (Loki)
**Pros:** Cheap. Only indexes `timestamp` and `labels`. Grep at query time.
**Cons:** Slower "Message Content" search.
**Verdict:** **Loki Logic** (Label Index) is winning for high-volume logs due to cost efficiency.

## 4. Trace Storage

### Option A: SQL
**Pros:** Easy.
**Cons:** Traces are trees (JSON). Rows don't map well. Transaction overhead.

### Option B: NoSQL (Cassandra) / Columnar
**Pros:** Fast write.
**Verdict:** **Cassandra/Scylla** or **ClickHouse** for Trace spans.

## Output Checklist

✔ **Sampling:** Head vs Tail tradeoffs  
✔ **Model:** Push (Scale) vs Pull (Simplicity)  
✔ **Logs:** Full Index vs Label Index (Cost vs Speed)  
✔ **Storage:** NoSQL suitability for Trace data
