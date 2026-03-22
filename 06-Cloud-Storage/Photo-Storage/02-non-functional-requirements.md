# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Photo Gallery Service

## Performance Requirements

### Latency
- **Scroll Performance:** 60fps scrolling. API must return metadata with pagination markers instantly.
- **Image Load:** Thumbnails < 100ms (CDN cached).
- **Upload:** Background, latency insensitive.

### Throughput
- **Ingress:** Massive. 10B photos/day * 5MB = 50 PB/day write.
- **Egress:** Burst read (User showing holiday photos).

## Scalability

### Storage
- **Capacity:** Infinite. This is an archival system.
- **Object Count:** Trillions.
- **Indexing:** Efficiently query "Photos I took in 2018 in London".

## Availability

### Uptime
- **Target:** 99.99%.
- **Durability:** 11 9s. LOSING A PHOTO IS UNACCEPTABLE. People trust us with memories.

## Reliability

### Deduplication
- Detect if user re-uploads same photo.
- **Idempotency:** Do not store duplicates on S3.

### Background Processing
- If thumbnail generation fails, retry.
- Ensure all photos are eventually searchable.

## Consistency

### Metadata
- Eventual Consistency is fine. If I take a photo, and it appears in search 10s later, that's okay.
- Gallery view should be strictly consistent per device (Session consistency).

## Efficiency (Cost)

### Storage Tiering
- **Hot:** Photos from last 30 days (SSD/S3 Standard).
- **Warm:** Last 1 year (S3 Infrequent Access).
- **Cold:** > 1 year (Glacier/Tape).
- **Retrieval:** Restoring from Cold -> Warm takes time, but acceptable for detailed view of old photo. Thumbnails always kept Hot.

## Security

### Privacy
- **ACLs:** Strictly private by default.
- **Shared Albums:** Complex permission logic.
- **EXIF Stripping:** Remove GPS data when generating public links (optionally).

## Output Checklist

✔ **Durability:** Zero data loss mandate  
✔ **Cost Efficiency:** Hot/Warm/Cold tiering strategy  
✔ **UX:** 60fps scrolling requires low-latency metadata API  
✔ **Consistency:** Eventual consistency accepted for indexing
