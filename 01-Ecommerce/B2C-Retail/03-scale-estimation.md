# Step 3 → Estimate Scale

## Goal
Convert NFR into concrete numbers to justify architecture decisions

## User Traffic Estimation

### Daily Active Users (DAU)
- **Assumption:** 10M DAU
- **Peak hours:** 6 PM - 10 PM (40% of traffic)
- **Conversion rate:** 5% (500K orders/day)

### Requests Per Second
```
Total users: 10M DAU
Each user makes: 50 requests/day (browse, search, view products)
Total requests: 500M requests/day

Normal Load:
500M / 86400 seconds ≈ 5,800 requests/sec

Peak Load (4-hour window with 40% traffic):
(500M × 0.4) / 14400 seconds ≈ 13,900 requests/sec

Flash Sale Spike (10x):
≈ 140,000 requests/sec
```

## Storage Estimation

### Product Catalog
```
Products: 1M products
Growth: 10K new products/month

Per Product Data:
- Metadata: 5 KB
- Images: 10 images × 500 KB = 5 MB
- Reviews: avg 50 reviews × 1 KB = 50 KB

Total per product: ≈ 5.05 MB
Total initial: 1M × 5.05 MB ≈ 5 TB
Annual growth: 120K products × 5.05 MB ≈ 606 GB/year
```

### User Data
```
Users: 50M total users (10M DAU)
Per user:
- Profile: 2 KB
- Addresses: 3 × 500 bytes = 1.5 KB
- Order history: avg 10 orders × 5 KB = 50 KB
- Wishlist: avg 20 items × 200 bytes = 4 KB

Total per user: ≈ 57.5 KB
Total: 50M × 57.5 KB ≈ 2.875 TB
```

### Order Data
```
Orders: 500K orders/day
Order data: 10 KB (order details, items, pricing)
Daily: 500K × 10 KB = 5 GB/day
Monthly: 150 GB/month
Annual: 1.8 TB/year
Retention: 5 years → 9 TB
```

### Total Storage
```
Product catalog: 5 TB (+ 606 GB/year)
User data: 2.875 TB
Order history (5 years): 9 TB
Logs & backups: 3 TB

Total: ≈ 20 TB (initial)
3-year projection: ≈ 30 TB
```

## Bandwidth Estimation

### Incoming Traffic (Writes)
```
Orders: 500K/day
Each order: 10 KB
Daily write: 5 GB/day
Write bandwidth: 5 GB / 86400 ≈ 60 KB/sec

Peak writes: 60 KB × 10 = 600 KB/sec
```

### Outgoing Traffic (Reads)
```
Product page views: 10M DAU × 30 pages/day = 300M page views
Each page: 
- HTML/CSS/JS: 500 KB
- Images: 2 MB (CDN cached)
- API data: 100 KB

Per page (non-cached): 600 KB
Daily: 300M × 600 KB = 180 TB/day
Bandwidth: 180 TB / 86400 ≈ 2 GB/sec

With CDN (80% cache hit):
Actual bandwidth: 2 GB × 0.2 ≈ 400 MB/sec
```

## Database Estimation

### Read/Write Ratio
```
Reads: 90% (product views, searches)
Writes: 10% (orders, reviews, inventory updates)

Read QPS: 5,800 × 0.9 = 5,220 queries/sec
Write QPS: 5,800 × 0.1 = 580 queries/sec

Peak Read QPS: 13,900 × 0.9 ≈ 12,500 queries/sec
Peak Write QPS: 13,900 × 0.1 ≈ 1,400 queries/sec
```

### Database Sizing
```
Active data: 20 TB
Indices: 20% of data = 4 TB
Replicas: 3× replication = 72 TB
Backups: 30-day retention = 600 GB

Total database storage: ≈ 75 TB
```

## Cache Estimation

### Cache Requirements
```
Hot products (top 20%): 200K products
Data per product: 5 KB (metadata only)
Total: 200K × 5 KB = 1 GB

User sessions: 100K concurrent
Session data: 10 KB per user
Total: 100K × 10 KB = 1 GB

Total cache: ≈ 5 GB (with overhead)
```

## Server Estimation

### Application Servers
```
Peak QPS: 13,900
Each server handles: 500 QPS
Required servers: 13,900 / 500 ≈ 28 servers
With redundancy (2×): 56 servers
```

### Database Servers
```
Master-slave setup:
- 1 master (writes)
- 5 read replicas
- 1 backup/failover

Total: 7 database servers
```

## Summary Table

| Metric | Normal | Peak | Flash Sale |
|--------|--------|------|------------|
| **Requests/sec** | 5.8K | 13.9K | 140K |
| **Read QPS** | 5.2K | 12.5K | 126K |
| **Write QPS** | 580 | 1.4K | 14K |
| **Bandwidth** | 400 MB/s | 1 GB/s | 4 GB/s |
| **Storage** | 20 TB | - | - |
| **Cache** | 5 GB | 10 GB | 20 GB |
| **App Servers** | 28 | 56 | 280 |

## Output Checklist

✔ **Load Estimation:** Calculated  
✔ **Storage Estimation:** Documented  
✔ **Network Estimation:** Complete  
✔ **Resource Planning:** Justified
