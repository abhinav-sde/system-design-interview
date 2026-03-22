# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Monitoring System

## Performance Requirements

### Latency
- **Ingestion:** Fast ACK to Agent. < 50ms.
- **Query (Recent):** < 1s (Last hour data).
- **Query (Historical):** < 10s (Last year data).
- **Alerting:** < 1 min from event to PagerDuty.

### Throughput
- **Metrics:** 10M Data Points / sec.
- **Logs:** 5 TB / day.
- **Traces:** 10,000 Spans / sec (Sampled).

## Scalability

### Database (TSDB)
- **Problem:** Writing 10M points/sec requires specialized TSDB (Influx/Prometheus/Victoriametrics).
- **Resampling:** Rollup raw data (10s resolution) to 1h resolution after 30 days.

## Reliability

### Data Loss
- **Metrics:** Gap in graph is annoying but acceptable.
- **Alerts:** **Critical**. Must VALIDATE alert logic even if storage is slow.
- **Logs:** Sampled loss involves trade-offs.

## Efficiency

### Storage Cost
- **Compression:** Delta-of-Delta (Gorilla) compression for timestamps/floats. (1.3 bytes per point).
- **Index:** Inverted Index for Tags (`env=prod`).

## Usability

### Query Language
- **Agility:** Needs powerful QL (PromQL/LogQL). `rate(http_requests_total[5m])`.

## Security

### Data Scrubbing
- **PII:** Logs often contain Passwords/Emails accidentally.
- **Scrubbing:** Agent must regex-mask `credit_card` patterns BEFORE sending.

## Output Checklist

✔ **Compression:** Gorilla compression necessity for TSDB  
✔ **Latency:** Sub-minute alerting requirement  
✔ **Cost:** Rollup/Downsampling strategy for long retention  
✔ **Security:** PII Scrubbing at the Agent level
