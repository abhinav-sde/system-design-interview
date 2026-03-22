# Step 3 → Estimate Scale

## Goal
Convert NFR into concrete numbers for C2C Marketplace

## User Traffic Estimation

### Active Users
- **MAU:** 50M
- **DAU:** 10M (20% stickiness)
- **Peak:** 15M (Weekends/Evenings)

### Requests Per Second
```
DAU: 10M
Daily Requests per user: 50 (Feed scroll, chat, search)
Total Requests: 500M/day

Average RPS:
500M / 86400 ≈ 5,800 req/sec

Peak RPS (Evening 2x):
≈ 11,600 req/sec
```

## Listing & Image Scale

### Listings Volume
```
New Listings: 5% of DAU post daily = 500K listings/day
Active Listings: 20M (avg 30 day expiry)
Sold Items: 200K/day
```

### Storage - Images (The Beast)
```
Each listing: 5 images
Avg image size: 2MB (upload) -> Compressed to 200KB variants
Storage per listing: 1MB total
Daily Storage: 500K * 1MB = 500 GB/day
Annual Storage: 500GB * 365 ≈ 180 TB/year

Metadata Storage:
Listing text + attributes: 5KB
Daily: 500K * 5KB = 2.5 GB/day
Total DB size (1 year): ~1 TB
```

## Chat Scale (High Write)

### Message Volume
```
Avg chats per DAU: 5
Avg messages per chat: 10
Total messages: 10M * 5 * 10 = 500M messages/day!

Write RPS (Chat):
500M / 86400 ≈ 5,800 msg/sec
Peak Chat RPS: ~12,000 msg/sec
```

### Chat Storage
```
Avg message size: 100 bytes
Daily storage: 500M * 100B = 50 GB/day
Annual Chat Storage: 18 TB/year
Retention: 1 year (hot), Archive (cold)
```

## Geo-Search Scale

### Reads
```
Feed views: 50% of traffic
Search: 30% of traffic (Geo-filtered)
Total Geo-queries: 400M/day
RPS: ~4,600 geo-queries/sec
```

## Bandwidth Estimation

### Ingress (Uploads)
```
500K listings * 10MB (raw images) = 5 TB/day
Ingress Speed: 5TB / 86400 ≈ 60 MB/sec
Peak Ingress: 120 MB/sec
```

### Egress (Downloads - Feed)
```
Feed view: 20 thumbnails * 20KB = 400KB
500M views/day * 400KB = 200 TB/day
Egress Speed: 200TB / 86400 ≈ 2.3 GB/sec (Heavy CDN usage)
```

## Infrastructure Estimation

### Database (Listings)
- Sharded PostgreSQL / DynamoDB
- Size: 1-5 TB

### Database (Chat)
- Cassandra / HBase (Write heavy)
- Size: 20 TB

### Object Storage (S3)
- Images: 200 TB+
- Tiered storage cost optimization

### Cache (Redis)
- Recent feeds, User sessions
- Size: ~100 GB RAM

### Servers
- API Nodes: ~50 large instances
- Chat WebSocket Nodes: ~100 instances (Stateful)
- Image Processors: ~20 instances (CPU heavy)

## Summary Table

| Metric | Value | Constraint |
|--------|-------|------------|
| **Write RPS (Listings)** | 6-12/sec | Moderate |
| **Write RPS (Chat)** | 6K-12K/sec | **High** |
| **Read RPS (Feed)** | 5K/sec | Moderate |
| **Storage (Images)** | 180 TB/yr | **High Cost** |
| **Storage (Chat)** | 18 TB/yr | High Write |
| **Bandwidth** | 2.3 GB/sec | **CDN Critical** |

## Output Checklist

✔ **User/Request Scale:** Calculated  
✔ **Storage Scale:** Image heavy nature identified  
✔ **Chat Scale:** High write throughput noted  
✔ **Bandwidth:** Significant egress identified  
✔ **Geo Scale:** Query volume estimated
