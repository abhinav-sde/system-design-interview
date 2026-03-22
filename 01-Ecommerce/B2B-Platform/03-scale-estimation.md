# Step 3 → Estimate Scale

## Goal
Convert NFR into concrete numbers for B2B Platform

## User Traffic Estimation

### Company and User Base
- **Companies:** 100K registered companies
- **Active Companies (Monthly):** 20K companies
- **Users per Company:** 5 average (1 admin, 4 buyers/managers)
- **Total Users:** 500K total, 100K DAU
- **Power Users:** 20% generate 80% of activity

### Requests Per Second
```
Active users: 100K DAU
Each user makes: 30 requests/day (fewer than B2C, but more complex)
Total requests: 3M requests/day

Normal Load:
3M / 86400 seconds ≈ 35 requests/sec

Business Hours (8 AM - 6 PM, 10 hours with 70% traffic):
(3M × 0.7) / 36000 seconds ≈ 58 requests/sec

Peak Load (Month/quarter end, 3x spike):
≈ 175 requests/sec

API Integrations:
ERP sync: 50K companies × 100 API calls/day = 5M calls/day
≈ 58 API calls/sec
Peak: 175 API calls/sec
```

## RFQ and Quote Estimation

### RFQ Volume
```
RFQs: 5K per day
Each RFQ broadcast to 10 suppliers average
Total quote opportunities: 50K/day
Quote response rate: 30%
Quotes generated: 15K/day

RFQs per second: 5K / 86400 ≈ 0.06 RFQ/sec (bulk operation)
Quotes per second: 15K / 86400 ≈ 0.17 quotes/sec
```

### Order Volume
```
Orders: 5K orders/day
Average order value: $10,000
Daily GMV: $50M
Peak (quarter end): 20K orders/day

Order conversion from RFQ: 30%
Direct orders (catalog): 20% of total
Orders per second: 5K / 86400 ≈ 0.06 orders/sec
Peak: 0.23 orders/sec
```

## Storage Estimation

### Product Catalog
```
Products: 5M products
Growth: 10K new products/month

Per Product Data:
- Metadata (specs, certifications): 50 KB (more detailed than B2C)
- Images: 15 images × 1 MB = 15 MB
- Technical documents (PDFs): 5 docs × 2 MB = 10 MB
- Videos: 2 videos × 50 MB = 100 MB (optional)

Light product (no videos): ≈ 25 MB
Heavy product (with videos): ≈ 125 MB

Average: 50 MB per product
Total: 5M × 50 MB ≈ 250 TB
Annual growth: 120K products × 50 MB ≈ 6 TB/year
```

### Company Data
```
Companies: 100K companies
Per company:
- Profile: 10 KB
- Users: 5 × 5 KB = 25 KB
- Documents (certs, licenses): 20 MB
- Order history: avg 50 orders × 20 KB = 1 MB
- RFQ history: avg 100 RFQs × 10 KB = 1 MB

Total per company: ≈ 22 MB
Total: 100K × 22 MB ≈ 2.2 TB
```

### RFQ and Quote Data
```
RFQs: 5K/day × 365 = 1.825M per year
Per RFQ: 15 KB (specs, requirements)
Annual: 1.825M × 15 KB ≈ 27 GB/year

Quotes: 15K/day × 365 = 5.475M per year
Per quote: 10 KB (pricing, terms)
Annual: 5.475M × 10 KB ≈ 55 GB/year

3-year retention: (27 + 55) × 3 ≈ 246 GB
```

### Order Data
```
Orders: 5K orders/day × 365 = 1.825M per year
Per order: 50 KB (items, shipping, invoice, PO)
Annual: 1.825M × 50 KB ≈ 91 GB/year

7-year retention (regulatory): 91 GB × 7 ≈ 637 GB
```

### Invoices and Documents
```
Invoices: 5K/day × 365 = 1.825M per year
Per invoice PDF: 200 KB
Annual: 1.825M × 200 KB ≈ 365 GB/year

7-year retention: 365 GB × 7 ≈ 2.5 TB
```

### Total Storage
```
Product catalog: 250 TB (+ 6 TB/year)
Company data: 2.2 TB
RFQs/Quotes (3 years): 246 GB
Orders (7 years): 637 GB
Invoices (7 years): 2.5 TB
Logs & backups: 5 TB

Total: ≈ 260 TB (initial)
3-year projection: ≈ 280 TB
```

## Bandwidth Estimation

### Incoming Traffic (Writes)
```
Orders: 5K/day
Each order: 50 KB
Daily write: 250 MB/day
Write bandwidth: 250 MB / 86400 ≈ 3 KB/sec

RFQs: 5K/day × 15 KB = 75 MB/day
Quotes: 15K/day × 10 KB = 150 MB/day

Product uploads (suppliers): 10K/day × 50 MB = 500 GB/day
Bulk uploads: 500 GB / 86400 ≈ 6 MB/sec

Peak writes: 6 MB × 3 = 18 MB/sec
```

### Outgoing Traffic (Reads)
```
Dashboard views: 100K DAU × 20 dashboards/day = 2M views
Each dashboard: 
- HTML/CSS/JS: 800 KB
- Charts/graphs: 200 KB
- Data via API: 500 KB

Per dashboard: 1.5 MB
Daily: 2M × 1.5 MB = 3 TB/day

Product catalog views: 100K users × 50 products/day = 5M product pages
Per page (cached images): 2 MB
Daily: 5M × 2 MB = 10 TB/day

API calls (ERP sync): 5M calls/day × 100 KB = 500 GB/day

Total daily outgoing: 13.5 TB/day
Bandwidth: 13.5 TB / 86400 ≈ 156 MB/sec

With CDN (60% cache hit for static):
Actual bandwidth: 156 MB × 0.4 ≈ 62 MB/sec
```

## Database Estimation

### Read/Write Ratio
```
Reads: 85% (catalog browsing, RFQ viewing)
Writes: 15% (orders, RFQs, quotes, catalog updates)

Read QPS: 58 × 0.85 = 49 queries/sec
Write QPS: 58 × 0.15 = 9 queries/sec

Peak Read QPS: 175 × 0.85 ≈ 149 queries/sec
Peak Write QPS: 175 × 0.15 ≈ 26 queries/sec
```

### Database Sizing
```
Active data: 260 TB
Indices: 25% of data = 65 TB
Replicas: 3× replication = 975 TB
Backups: 90-day retention = 23 TB

Total database storage: ≈ 1 PB
```

## Cache Estimation

### Cache Requirements
```
Hot products (top 10%): 500K products
Data per product: 50 KB (metadata, no media)
Total: 500K × 50 KB = 25 GB

Active companies: 20K
Company data: 22 MB per company
Total: 20K × 22 MB = 440 GB

Active RFQs (last 7 days): 35K RFQs
Per RFQ: 15 KB
Total: 35K × 15 KB = 525 MB

User sessions: 50K concurrent
Session data: 20 KB per user (more context than B2C)
Total: 50K × 20 KB = 1 GB

Total cache: ≈ 470 GB (with overhead, round to 500 GB)
```

## Server Estimation

### Application Servers
```
Peak QPS: 175
Each server handles: 100 QPS (lower than B2C due to complex queries)
Required servers: 175 / 100 ≈ 2 servers
With redundancy (3×): 6 servers

API servers (for integrations):
Peak API calls: 175 calls/sec
Each server: 200 API calls/sec
Required: 1 server
With redundancy: 3 servers
```

### Database Servers
```
Master-master setup for writes:
- 2 masters (active-active)
- 6 read replicas
- 1 backup/failover

Total: 9 database servers
```

### Background Workers
```
For bulk operations, report generation, ETL:
- 5 worker nodes
- Auto-scale during peak (quarter end)
```

## Integration Load

### ERP/API Integration
```
Companies with API integration: 10K (20% of active)
API calls per company: 100/day
Total API calls: 1M/day
API calls per second: 1M / 86400 ≈ 12 calls/sec
```

## Summary Table

| Metric | Normal | Peak | Quarter End |
|--------|--------|------|-------------|
| **Requests/sec** | 58 | 175 | 350 |
| **API Calls/sec** | 12 | 36 | 72 |
| **Read QPS** | 49 | 149 | 298 |
| **Write QPS** | 9 | 26 | 52 |
| **Bandwidth** | 62 MB/s | 186 MB/s | 372 MB/s |
| **Storage** | 260 TB | - | - |
| **Cache** | 500 GB | 750 GB | 1 TB |
| **App Servers** | 2 | 6 | 12 |
| **RFQs/day** | 5K | 15K | 30K |
| **Orders/day** | 5K | 20K | 40K |

## B2B-Specific Metrics

### Business Metrics
```
Average Order Value (AOV): $10,000
Daily GMV: $50M
Monthly GMV: $1.5B
Annual GMV: $18B

RFQ to Quote conversion: 30%
Quote to Order conversion: 30%
Overall RFQ to Order: 9%

Average negotiation cycle: 5 days
Average payment terms: Net 45
```

### Cost Estimation (Monthly)
```
Infrastructure:
- Servers (15 instances): $5,000
- Database (1 PB): $50,000
- CDN (60% hit rate): $10,000
- Storage (260 TB): $6,500
- Bandwidth: $5,000

Total infrastructure: ~$76,500/month

Revenue share model: 2% of GMV
Monthly revenue: $1.5B × 0.02 = $30M
Infrastructure cost as % of revenue: 0.25%
```

## Output Checklist

✔ **Load Estimation:** B2B-specific patterns  
✔ **Storage Estimation:** Including documents and compliance  
✔ **Network Estimation:** API integration load  
✔ **Resource Planning:** Justified for enterprise scale  
✔ **Business Metrics:** GMV, AOV, conversion rates
