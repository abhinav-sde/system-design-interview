# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Distributed Tracing and TSDB Storage

## 1. Distributed Tracing (Span Context)

**Problem:** How to link Service A -> Service B?
**Solution:** Header Propagation (W3C Trace Context).
- **Service A:** Generates `TraceID: 123` and `SpanID: 456`.
- **Call:** `HTTP GET /api/b` with Headers `X-B3-TraceId: 123`, `X-B3-ParentSpanId: 456`.
- **Service B:** Reads Headers. Generates `SpanID: 789`. Parent is `456`.
- **Result:** Tree structure constructed by backend.

## 2. Tail-Based Sampling

**Head Sampling:** "Record 1% of requests".
- *Issue:* You miss the interesting Error trace (if it wasn't in the 1%).
**Tail Sampling:** "Record ALL, wait for completion, Keep if Error".
- **Architecture:**
  - All Spans -> Kafka Group `SamplingSvc`.
  - `SamplingSvc` buffers spans in RAM for 60 seconds (Wait for trace to finish).
  - **Check:** Did any span have `Error=True` or `Duration > 2s`?
  - **Decision:** If yes, flush to DB. If no, Drop (or keep 1%).
- *Cost:* High RAM usage to buffer live traces.

## 3. TSDB Compression (Gorilla)

**Concept:** Timestamps usually increase by fixed amount (+10s).
- **Delta:** `T2 - T1 = 10`.
- **Delta-of-Delta:** `(T3-T2) - (T2-T1) = 0`.
- **Storage:** Store `0` (1 bit).
- **Result:** 64-bit Timestamp -> ~1 bit.

## 4. Alerting (Evaluation)

**Logic:** `avg(req_latency) > 200ms`.
- **Sharding:** Alert Rules are sharded.
  - Workers 1-10 evaluate rules A-F.
- **State:** "Sliding Window" kept in memory.
- **Deduplication:** Don't ping Slack every second. "Group Alerts" -> 1 Notification / 30 mins.

## Output Checklist

✔ **Tracing:** Header propagation (W3C/B3) explained  
✔ **Sampling:** Tail-based sampling logic and buffering cost  
✔ **Compression:** Delta-of-Delta algorithm  
✔ **Alerting:** Deduplication and State management
