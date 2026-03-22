# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Feed Generation, Schema, and APIs

## Database Schema

### Post Table (Cassandra/ScyllaDB)
Optimized for "Get all posts by User X sorted by time".

```cql
CREATE TABLE posts (
    user_id UUID,
    post_id TIMEUUID, -- Contains timestamp
    content TEXT,
    media_urls LIST<TEXT>,
    media_type TEXT,
    location TEXT,
    created_at TIMESTAMP,
    PRIMARY KEY ((user_id), post_id)
) WITH CLUSTERING ORDER BY (post_id DESC);

-- Partition Key: user_id (Group posts by user)
-- Clustering Key: post_id (Sort by time descending)
```

### Social Graph (Sharded PostgreSQL or GraphDB)
Modeled as adjacency list.

```sql
CREATE TABLE follows (
    follower_id UUID,
    followee_id UUID,
    created_at TIMESTAMP,
    PRIMARY KEY (follower_id, followee_id)
);
-- Index for Fan-out: "Who follows User X?"
CREATE INDEX idx_followee ON follows (followee_id);
```

### User Feed Cache (Redis)
Key: `feed:{user_id}`
Value: List of `post_id`

```bash
# Redis Commands
LPUSH feed:1001 "post:555" "post:554"
LTRIM feed:1001 0 800  # Keep only top 800
LRANGE feed:1001 0 20 # Get page 1
```

## API Design

### REST vs GraphQL
- **GraphQL** is superior here. Client can request exactly what it needs (e.g., just author name + avatar + post post, no comments).
- Saves bandwidth on mobile.

### GraphQL Schema Definition
```graphql
type Post {
  id: ID!
  author: User!
  content: String
  media: [Media]
  likeCount: Int
  isLikedByMe: Boolean
  createdAt: String
}

type Query {
  getFeed(cursor: String, limit: Int): FeedConnection
  getUserPosts(userId: ID!, cursor: String): PostConnection
}

type Mutation {
  createPost(input: PostInput!): Post
  likePost(postId: ID!): LikeResponse
}
```

### Feed Generation Algorithm (Pseudo-code)

```python
class FeedService:
    def get_feed(self, user_id, limit=20):
        # 1. Get Push Feed (Regular users)
        post_ids = redis.lrange(f"feed:{user_id}", 0, limit)
        
        # 2. Get Pull Feed (Celebrities)
        # Get list of VIPs followed
        vips = user_graph_cache.get_vips(user_id)
        
        vip_posts = []
        for vip in vips:
             # Fetch latest, minimal query
             vip_posts.extend(post_db.get_latest(vip, limit))
             
        # 3. Merge & Sort
        all_posts = merge_and_sort_by_time(post_ids, vip_posts)
        
        # 4. Slice Page
        page_posts = all_posts[:limit]
        
        # 5. Hydrate Data (Fetch content + Likes status)
        return self.hydrate_content(page_posts, viewer_id=user_id)
```

## Fan-out Worker (The Engine)

### Push Logic Implementation
```python
def on_new_post_event(event):
    author_id = event.user_id
    post_id = event.post_id
    
    # 1. Check if Celebrity
    follower_count = graph_service.get_follower_count(author_id)
    if follower_count > 500_000:
        return # Skip Push, let Pull handler do it
        
    # 2. Get Followers (Batched)
    # Generator to handle huge lists efficiently
    followers_generator = graph_service.get_followers_stream(author_id)
    
    # 3. Push to Redis Pipelines
    for batch in followers_generator.batch(100):
        pipeline = redis.pipeline()
        for follower in batch:
            pipeline.lpush(f"feed:{follower.id}", post_id)
            pipeline.ltrim(f"feed:{follower.id}", 0, 800)
        pipeline.execute() # Atomic batch
```

## Image/Video Processing
Async pipeline using **Message Queue** (SQS/Kafka).

1. **Upload:** Client gets Presigned URL -> Uploads to S3 `raw/` bucket.
2. **Trigger:** S3 Event -> Lambda / Worker.
3. **Process:** 
   - Generate Thumbnails (100px, 300px, 600px).
   - Generate HLS Stream (for video adaptive bitrate).
   - Content Moderation Scan (SafeSearch).
4. **Finalize:** Move to `public/` bucket -> Update DB status `READY`.
5. **Serve:** CDN pulls from `public/`.

## Output Checklist

✔ **Schema:** Cassandra (Time-series) + Redis (Lists)  
✔ **API:** GraphQL preference justified  
✔ **Algorithm:** Merge logic for Hybrid Feed  
✔ **Worker:** Efficient batch processing for Fan-out  
✔ **Media:** Async pipeline design
