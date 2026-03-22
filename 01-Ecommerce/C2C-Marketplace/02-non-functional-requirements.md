# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for C2C Marketplace

## Performance Requirements

### Latency
- **Feed Load:** < 500ms (Location-based query)
- **Search:** < 1 second (Geo + Filters)
- **Image Upload:** < 2 seconds (Compression + CDN)
- **Chat Message:** < 100ms (Real-time)
- **Notification:** < 2 seconds

### Throughput
- Support 10M concurrent users (Global scale)
- 1M new listings per day
- 100M chat messages per day
- 500M feed views per day

## Scalability

### User Growth
- **Current:** 1M MAU
- **1 Year:** 10M MAU
- **3 Years:** 100M MAU

### Content Handling
- **Images:** Heavy load (User generated content)
  - 5 images per listing
  - 5M images daily
- **Chat:** High write volume
- **Geo-Index:** High read volume for location queries

## Availability

### Uptime Requirements
- **Target:** 99.9% uptime (8.7 hours downtime/year)
- **Chat Service:** 99.99% (Communication is key)
- **Payments:** 99.999%
- **Search/Feed:** Eventual consistency OK

### Disaster Recovery
- **RTO:** < 4 hours
- **RPO:** < 1 hour
- Active-Passive multi-region for core services

## Consistency

### Eventual Consistency (Most Features)
- **Listings:** Can show up with slight delay
- **Feed:** Doesn't need to be perfectly synchronized
- **Search Index:** 1-5 minute lag acceptable
- **View Counts:** Approximate is fine

### Strong Consistency (Money & Chat)
- **Payments/Escrow:** ACID required
- **Order Status:** Strong consistency
- **Chat:** Order of messages must be preserved

## Security & Trust (Critical for C2C)

### Fraud Prevention
- **Scam Detection:** ML models for listing text/images
- **Chat Monitoring:** Detect off-platform diversion
- **Image Safety:** Detect NSFW/Illegal content
- **Bot Protection:** CAPTCHA on listing creation

### Data Privacy
- **PII masking:** Hide phone/email in chat
- **Location Fuzzing:** Don't show exact home address
- **General GDPR/CCPA compliance**

## Reliability

### Listing Durability
- Images must never be lost (S3 + Backup)
- Chat history preserved for disputes
- Zero data loss for transaction records

## C2C-Specific Requirements

### Location Services
- Efficient Geospatial Indexing (Geohash/S2)
- "Near Me" radius queries
- Location update handling

### Real-Time Interaction
- Push notifications for Chat/Offers
- WebSocket connections for active chats
- Presence indicators (Online/Last seen)

## Output Checklist

✔ **Performance:** Tuned for Feed/Chat  
✔ **Scalability:** UGC focus (Images)  
✔ **Availability:** Tiered (Chat > Feed)  
✔ **Security:** Fraud/Scam focus  
✔ **Consistency:** Mostly Eventual  
✔ **C2C Specifics:** Location, Real-time
