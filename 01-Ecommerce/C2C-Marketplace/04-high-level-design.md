# Step 4 → High Level Design (HLD)

## Goal
System architecture for C2C Marketplace (Location & Chat focus)

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                        CLIENTS                               │
│       Mobile App (iOS/Android)       Web Browser             │
└──────────────┬───────────────────────────────▲───────────────┘
               │                               │
      HTTP/REST│                     WebSocket │ (Chat/Notifications)
      ┌────────▼────────┐             ┌────────▼────────┐
      │    CDN (Images)  │             │   Load Balancer │
      │   (CloudFront)   │             │    (L7 / ALB)   │
      └─────────────────┘             └────────┬────────┘
                                               │
                                     ┌─────────▼─────────┐
                                     │    API Gateway    │
                                     │  (Auth, Routing)  │
                                     └─────────┬─────────┘
                                               │
        ┌──────────────┬───────────────────────┼───────────────────────┬──────────────┐
        │              │                       │                       │              │
┌───────▼──────┐ ┌─────▼───────┐       ┌───────▼───────┐       ┌───────▼──────┐ ┌─────▼──────┐
│ User Service │ │Listing Svc  │       │  Search Svc   │       │ Chat Service │ │Payment Svc │
│  (Profile/   │ │ (CRUD/Img)  │       │(Geo/Elastic)  │       │ (Real-time)  │ │ (Escrow)   │
│   Trust)     │ │             │       │               │       │              │ │            │
└───────┬──────┘ └─────┬───────┘       └───────┬───────┘       └───────┬──────┘ └─────┬──────┘
        │              │                       │                       │              │
        │      ┌───────▼───────┐               │               ┌───────▼──────┐       │
   PostgreSQL  │ Image Process │               │               │Presence Cache│  PostgreSQL
    (Users)    │   Worker      │               │               │   (Redis)    │ (Transactions)
               └───────┬───────┘               │               └───────┬──────┘
                       │                 Elasticsearch                 │
               ┌───────▼───────┐                               ┌───────▼──────┐
               │Object Storage │ <------- Sync/Index --------> │Chat History  │
               │     (S3)      │                               │ (Cassandra)  │
               └───────────────┘                               └──────────────┘
```

## Component Breakdown

### 1. API Gateway
- **Auth:** JWT validation
- **Geo-Routing:** Route to nearest region
- **Rate Limit:** Prevent scraping
- **Protocol:** HTTP/2 for API, WebSocket for Chat

### 2. Microservices

#### Listing Service
- **Write:** Create/Edit listing
- **Read:** Get listing details
- **Image Handling:** Presigned URLs for S3 upload
- **DB:** Sharded PostgreSQL (shard by Listing ID)

#### Search Service (Geo-Core)
- **Engine:** Elasticsearch with Geospatial support
- **Indexing:** Consumes Kafka events from Listing Service
- **Query:** "Items within 5km of [Lat, Long]"
- **Filters:** Category, Price, Condition

#### Chat Service (High Scale)
- **Protocol:** Persistent WebSocket connection
- **State:** Maintains "Who is online" in Redis
- **Storage:** Cassandra (Wide-column store) for message history
- **Inbox:** Inbox-based partitioning

#### User & Trust Service
- **Profile:** Ratings, Reviews, Verification badges
- **Safety:** Models checking user behavior scores
- **DB:** PostgreSQL

#### Payment & Escrow Service
- **Escrow Logic:** Hold funds -> Buyer Confirm -> Release
- **Integration:** Stripe Connect / PayPal Marketplace
- **State Machine:** Pending -> Paid -> Shipped -> Delivered -> Released

### 3. Data Flow Examples

#### Flow: Posting an Item (with Location)
1. App -> Listing Service -> Create Draft
2. App -> S3 (Upload Images)
3. Listing Service -> Confirm Upload -> Queue Analysis
4. Image Worker -> Scan (NSFW) -> Resize -> Updates DB
5. Listing Service -> Kafka (ItemCreated)
6. Search Service -> Index (Geo + Text)
7. Notification Svc -> Notify active buyers in radius

#### Flow: Feed Generation (Read)
1. App -> API Gateway -> Search Service
2. Query: `Input: {Lat, Long, Radius: 5km, Sort: Recency}`
3. Elasticsearch -> Returns List of ItemIDs
4. App -> Listing Service (Batch Get Details) -> Cache
5. App -> CDN (Load Images)

#### Flow: Real-time Chat
1. Buyer App -> WebSocket -> Chat Logic
2. Logic -> Redis (Check Seller Online?)
   - **Online:** Push via WebSocket
   - **Offline:** Push Notification (FCM/APNS)
3. Logic -> Cassandra (Persist Message)

### 4. Distributed Data Strategy

#### Sharding
- **Listings:** Shard by `ListingID` (Balanced)
- **Chat:** Shard by `ConversationID` (Keep chat history together)
- **Search:** Shard by `Geohash` (Optimize local queries)

#### Caching
- **Feed:** Cache "Search Results for Geohash X" (TTL 5 mins)
- **Items:** Cache Listing Details (TTL 30 mins)
- **Images:** Aggressive CDN caching (1 year)

## Output Checklist

✔ **Architecture Diagram:** Hybrid HTTP/WS  
✔ **Geo-Search:** ELK/Geospatial integration  
✔ **Chat Architecture:** Separate WS + Cassandra path  
✔ **Image Pipeline:** Async processing  
✔ **Escrow Flow:** Service integration
