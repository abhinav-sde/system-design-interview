# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for BI Tool

## Performance Requirements

### Latency
- **Direct Query:** Depends on DB. System overhead < 100ms.
- **Extract (Cached):** < 1s.
- **Rendering:** < 2s (Browser DOM).

### Throughput
- **Scheduler:** Trigger 500 reports at 9:00 AM.
- **Concurrency:** Handling "Monday Morning" spike.

## Scalability

### Calculation Engine
- **In-Memory:** If using "Extract" mode, the BI tool loads data into RAM (VertiPaq/Hyper).
- **Scale:** Needs massive RAM servers (256GB - 1TB RAM) for fast in-memory aggregation.

## Availability

### Uptime
- **Target:** 99.5% (Internal tool).
- **Maintenance:** Nightly maintenance windows common.

## Reliability

### Information Consistency
- **Truth:** Dashboards must match the DW.
- **Versioning:** "Draft" vs "Published" dashboard versions.

## Efficiency

### Optimization
- **Pushdown:** Push aggregation to DB. Don't pull 1M rows to BI Server to sum them. Run `SUM()` in Snowflake.

## Security

### Access Control
- **RBAC:** Admin / Editor / Viewer.
- **RLS (Row Level Security):** Filter applied to WHERE clause automatically. `WHERE region = 'UserRegion'`.

## Output Checklist

✔ **Compute:** In-Memory engine RAM requirements  
✔ **Optimization:** Predicate Pushdown necessity  
✔ **Security:** RLS injection logic  
✔ **Concurrency:** Queuing scheduled reports
