# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Listings, Geo-Search, and Chat

## Database Schema (PostgreSQL)

### Users & Trust
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    username VARCHAR(50),
    phone_hash VARCHAR(64),
    location_point GEOGRAPHY(Point), -- Home location
    trust_score INT DEFAULT 50,
    verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP
);

CREATE TABLE ratings (
    rating_id UUID PRIMARY KEY,
    reviewer_id UUID REFERENCES users(user_id),
    target_id UUID REFERENCES users(user_id),
    score INT CHECK (score BETWEEN 1 AND 5),
    comment TEXT,
    transaction_id UUID
);
```

### Listings (Sharded)
```sql
CREATE TABLE listings (
    listing_id UUID PRIMARY KEY,
    seller_id UUID NOT NULL,
    title VARCHAR(100),
    description TEXT,
    price DECIMAL(10,2),
    currency VARCHAR(3),
    category_id INT,
    -- Geospatial Data
    lat DOUBLE PRECISION,
    long DOUBLE PRECISION,
    geohash VARCHAR(12),
    location GEOGRAPHY(Point),
    
    status VARCHAR(20) DEFAULT 'ACTIVE', -- ACTIVE, SOLD, EXPIRED
    images JSONB, -- ["url1", "url2"]
    created_at TIMESTAMP
);
-- Index for simple location queries backing standard SQL
CREATE INDEX idx_listing_geo ON listings USING GIST (location);
CREATE INDEX idx_listing_geohash ON listings (geohash);
```

## Chat Schema (Cassandra/ScyllaDB)

```cql
/* 
 Partition Key: conversation_id (Groups messages of a chat)
 Clustering Key: message_id (TimeUUID - Sorted by time)
*/
CREATE TABLE chat_messages (
    conversation_id UUID,
    message_id TIMEUUID,
    sender_id UUID,
    content TEXT,
    media_url TEXT,
    status TEXT, -- SENT, DELIVERED, READ
    PRIMARY KEY (conversation_id, message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);

CREATE TABLE user_conversations (
    user_id UUID,
    last_message_time TIMESTAMP,
    conversation_id UUID,
    other_user_id UUID,
    listing_id UUID,
    PRIMARY KEY (user_id, last_message_time)
) WITH CLUSTERING ORDER BY (last_message_time DESC);
```

## API Design

### REST API (Listings)

```http
POST /api/v1/listings
Body: {
  "title": "iPhone 13",
  "price": 500,
  "lat": 37.7749,
  "long": -122.4194,
  "images": ["s3-key-1", "s3-key-2"]
}

GET /api/v1/feed?lat=37.77&long=-122.41&radius=10km
Response: [
  { "id": "uuid", "title": "iPhone", "dist": "1.2km", "thumb": "url" }
]
```

### Geo-Search Implementation (Elasticsearch)

```json
// Query DSL for Feed
{
  "query": {
    "bool": {
      "must": [
        { "match": { "status": "ACTIVE" } }
      ],
      "filter": {
        "geo_distance": {
          "distance": "10km",
          "location": {
            "lat": 37.7749,
            "lon": -122.4194
          }
        }
      }
    }
  },
  "sort": [
    {
      "_geo_distance": {
        "location": { "lat": 37.77, "lon": -122.41 },
        "order": "asc",
        "unit": "km"
      }
    },
    { "created_at": "desc" }
  ]
}
```

### Chat Real-Time Logic (Node.js/Go)

```javascript
// WebSocket Handler
ws.on('connection', (socket) => {
    const userId = authenticate(socket);
    socket.join(`user:${userId}`);
    redis.set(`online:${userId}`, serverId); // Presence
});

ws.on('message', async (data) => {
    const { toUser, content, convId } = data;
    
    // 1. Persist to Cassandra
    await cassandra.execute(insertMsgQuery, [convId, now(), userId, content]);
    
    // 2. Check if Recipient is Online
    const recipientServer = await redis.get(`online:${toUser}`);
    
    if (recipientServer) {
        // Push to that server -> socket
        pubsub.publish(recipientServer, { toUser, content });
    } else {
        // Send Push Notification
        pushQueue.add({ userId: toUser, body: "New Message!" });
    }
});
```

## Image Processing Pipeline

```python
def handle_image_upload(event):
    s3_key = event['key']
    
    # 1. Safety Check (Rekognition/Vision API)
    safety = detect_unsafe_content(s3_key)
    if not safety.passed:
        delete_image(s3_key)
        flag_user(event['userId'])
        return

    # 2. Optimization
    optimize_image(s3_key, formats=['webp', 'jpeg'], sizes=['thumb', 'full'])
    
    # 3. CDN Prime
    cdn_prime(s3_key)
```

## Geohashing Strategy

For efficient lookups without always hitting Elasticsearch:
1. Compute Geohash (length 6 ~1.2km) for listing.
2. Store `geohash` column in DB.
3. Query: `SELECT * FROM listings WHERE geohash LIKE '9q8yy%'`
4. This finds rough neighbors, then filter by exact distance.

## Output Checklist

✔ **DB Schema:** PostgreSQL (Geo) + Cassandra (Chat)  
✔ **API Specs:** Listing creation & Feed query  
✔ **Search Query:** Elasticsearch Geo-DSL  
✔ **Chat Code:** WebSocket + Redis Presence logic  
✔ **Geohashing:** Optimization strategy explained
