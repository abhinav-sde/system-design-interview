# Step 4 → High Level Design (HLD)

## Goal
System architecture for Feed-Based Social Platform (Fan-out Architecture)

## Architecture Diagram

```
┌────────────────────────────────────────────────────────┐
│                        CLIENTS                         │
│             Mobile App         Web Browser             │
└───────────────▲────────────────────────▲───────────────┘
                │                        │
       Media CDN│              API(JSON) │
     ┌──────────▼─────────┐    ┌─────────▼─────────┐
     │  CloudFront / Akamai│    │   Load Balancer   │
     └────────────────────┘    │     (Layer 7)     │
                               └─────────┬─────────┘
                                         │
                               ┌─────────▼─────────┐
                               │    API Gateway    │
                               │  (Auth, RateLimit)│
                               └─────────┬─────────┘
          ┌──────────────────────────────┼──────────────────────────────┐
          │                              │                              │
  ┌───────▼───────┐              ┌───────▼───────┐              ┌───────▼───────┐
  │  Read API     │              │  Write API    │              │  Media Svc    │
  │ (Feed Service)│              │ (Post Service)│              │ (Upload/Trans)│
  └───────┬───────┘              └───────┬───────┘              └───────┬───────┘
          │                              │                              │
  ┌───────▼───────┐              ┌───────┴───────┐              ┌───────▼───────┐
  │  Feed Cache   │◄────Push─────┤ Fan-out Svc   │              │ Object Store  │
  │ (Redis Cluster)│              │ (Worker Pool) │              │     (S3)      │
  └───────┬───────┘              └───────┬───────┘              └───────────────┘
          │                              │Pull
  ┌───────▼───────┐              ┌───────▼───────┐
  │   Graph DB    │              │   Post DB     │
  │ (Follow/User) │              │ (Cassandra)   │
  └───────────────┘              └───────────────┘
          │
  ┌───────▼───────┐
  │  Interaction  │
  │      DB       │
  │ (Likes/Comms) │
  └───────────────┘
```

## Component Breakdown

### 1. API Services
- **Write API (Post Svc):** Handles post creation, validation, metadata storage.
- **Read API (Feed Svc):** Retrieves feed for user.
  - Checks **Feed Cache** first (Pre-computed).
  - If empty, falls back to **Fan-out Service** (Pull model).
- **Media Service:** Handles presigned URLs, uploads, and triggers async processing (resize/transcode).

### 2. The Core Engine: Fan-out Service
Responsible for Feed Generation. Uses hybrid **Push/Pull** model.

#### Push Model (Fan-out on Write)
- **For Non-Celebrities:**
  1. User A posts.
  2. Service fetches User A's followers (e.g., 500 people).
  3. Service pushes Post ID to all 500 followers' Feed Cache (Redis Lists).
  4. **Pro:** Feed read is O(1) - extremely fast.
  5. **Con:** "Justin Bieber" problem (Pushing to 100M followers is slow).

#### Pull Model (Fan-out on Read)
- **For Celebrities:**
  1. Celebrity posts.
  2. Write to DB only (No push).
  3. When Follower reads feed, fetch celebrity posts dynamically and merge.
  4. **Pro:** Write is fast O(1).
  5. **Con:** Read is slower (requires DB queries).

#### Hybrid Model (Chosen)
- Regular users = Push.
- Celebrities (>500K followers) = Pull.
- Feed Reader merges results at runtime.

### 3. Data Storage
- **Post DB:** Cassandra/ScyllaDB.
  - Why? Write-heavy, massive scale, need retrieval by `user_id` + `timestamp`.
- **Graph DB:** TAO (Facebook custom) or Neo4j/Postgres (Sharded).
  - Stores `(Subject, Predicate, Object)` -> `(UserA, FOLLOWS, UserB)`.
- **Interaction DB:** Cassandra.
  - Stores Likes/Comments. High write throughput.

### 4. Feed Cache (Redis)
- Stores **Timeline** as a List of PostIDs: `User:123:Feed -> [Post:99, Post:98, Post:97...]`
- Max length: ~800 IDs (Users rarely scroll past 800 posts).
- Data type: Redis Sorted Set or List.

### 5. Asynchronous Workers (Kafka)
- **Notification Worker:** "User A liked your post" -> Push Notification.
- **Analytics Worker:** Stream events to Hadoop/Snowflake.
- **Search Worker:** Index post text into Elasticsearch for search.

## Data Flow Examples

### Flow: Posting (Non-Celebrity)
1. User calls `POST /api/posts`.
2. Post Service saves to **Post DB**.
3. Post Service publishes `PostCreated` event to Kafka.
4. **Fan-out Worker** consumes event.
5. Worker queries **Graph DB** for followers.
6. Worker updates **Feed Cache** for all followers (Prepend PostID).
7. Followers see new post instantly on refresh.

### Flow: Reading Feed
1. User calls `GET /api/feed`.
2. Feed Service queries **Feed Cache** (Redis) for regular posts.
3. Feed Service queries **Graph DB** for "Celebrities User follows".
4. Feed Service queries **Post DB** for recent celebrity posts.
5. Merges Push + Pull lists by timestamp.
6. Hydrates Post content (Image URLs, Text) from Post DB/Cache.
7. Checks **Interaction DB** ("Did I already like this?").
8. Returns JSON response.

## Output Checklist

✔ **Architecture Diagram:** Fan-out centric  
✔ **Hybrid Strategy:** Solves "Justin Bieber" problem  
✔ **Feed Cache:** Redis usage explained  
✔ **Storage Choice:** Cassandra for Posts (Time-series nature)  
✔ **Flows:** Detailed Write/Read paths
