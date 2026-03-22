# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Web Analytics Platform (like Google Analytics, Mixpanel, Amplitude)

## Core Use Cases

### Data Collection (SDK)
- **Track Pageview:** User visits a URL.
- **Track Event:** User clicks "Sign Up" button.
- **Identify User:** Associate anonymous session with UserID `123`.
- **User Properties:** Device Type, Geo, Browser.

### Data Reporting (Dashboard)
- **Real-time View:** "500 users on site right now".
- **Funnel Analysis:** Homepage -> Signup -> Purchase.
- **Retention:** Cohort analysis (Day 1, Day 7 retention).
- **Segmentation:** "Show me iOS users from France".

## Core Features (MVP)

✅ JS Beacon (1x1 Pixel / API)  
✅ Sessionization Engine  
✅ Timeseries Database  
✅ Query Engine (Group By, Filter)  
✅ Interactive Dashboard  

## Optional Features (Nice-to-Have)

⭐ A/B Testing Integration  
⭐ Heatmaps (Click tracking)  
⭐ Session Replay (Video-like)  
⭐ Machine Learning (Anomaly Detection)  

## Scope Boundaries

### In Scope
- Storing raw events.
- Aggregating metrics (Count, Sum, Avg).
- High-volume ingestion.

### Out of Scope
- Marketing Automation (Sending emails based on events).
- Operational Monitoring (CPU usage) - That's APM.

## Example Clarification Questions

**Q1:** Latency for Reports?  
**A:** < 5s for standard queries. Real-time view < 10s lag.

**Q2:** Data Volume?  
**A:** 1 Billion hits/day. 100TB per month.

**Q3:** Accuracy?  
**A:** **Approximate** is okay for "Unique Users" (HyperLogLog). Exact counts needed for "Purchase Value".

**Q4:** Multi-tenancy?  
**A:** Yes. SaaS platform hosting thousands of websites.

## User Workflows

### Workflow 1: Ingestion
```
User loads page.
JS SDK fires `POST /collect { event: 'pageview', url: '/home', ts: 12345 }`.
Load Balancer receives.
Pushed to Kafka.
Returns 202 Accepted (Invisible 1x1 GIF).
```

### Workflow 2: Reporting
```
Analyst queries: "DAU for last 30 days".
Query Engine scans aggregated data.
Returns: [ {date: 'Jan 1', count: 500}, ... ].
Dashboard renders Line Chart.
```

## Key Challenges specific to Analytics
1.  **Write Heavy:** 100% Write, 1% Read.
2.  **Cardinality:** High cardinality dimensions (URL paths with IDs `/user/123/profile` need normalization).
3.  **Late Events:** Mobile devices sending events after reconnecting (Offline mode).

## Output Checklist

✔ **Ingestion:** High-throughput write requirement  
✔ **Reporting:** Funnel and Cohort query types  
✔ **Approximation:** Acceptance of probabilistic structures for Uniques  
✔ **Tenancy:** Logic for isolating customer data
