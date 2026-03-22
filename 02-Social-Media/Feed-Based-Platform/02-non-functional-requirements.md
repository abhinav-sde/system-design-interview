# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Feed-Based Social Platform

## Performance Requirements

### Latency
- **Feed Load:** < 200ms (Critical for engagement)
- **Post Creation:** < 500ms (perceived), actual background upload can take longer
- **Interaction (Like):** < 100ms (Optimistic UI updates)
- **Notification:** < 2 seconds from event

### Throughput
- **Read Heavy:** 100:1 Read/Write ratio
- **Feed Reads:** 500M DAU * 20 reads/day = 10 Billion feeds/day
- **Writes (Posts):** 500M DAU * 0.2 posts/day = 100 Million posts/day
- **Writes (Likes):** 500M DAU * 10 likes/day = 5 Billion likes/day

## Scalability

### User Growth
- **Current:** 100M MAU
- **1 Year:** 500M MAU
- **3 Years:** 2 Billion MAU (Global dominance)

### Content Volume
- **Images:** 500M photos/day
- **Videos:** 50M videos/day
- **Metadata:** Billions of graph edges (follows)

## Availability

### Uptime Requirements
- **Target:** 99.99% (Highly Available)
- **Feed degradation:** Show older cache if recommendation engine fails
- **Write availability:** Critical, never block a user from posting (buffer if needed)

### CAP Theorem Choice
- **AP (Availability & Partition Tolerance)**
- It's better to show a slightly stale feed than *no* feed.
- "Like" counts can be approximate (eventual consistency).

## Consistency

### Eventual Consistency (Acceptable)
- **Feed:** Doesn't need to contain a post created 1ms ago.
- **Like Counts:** 100 vs 105 likes doesn't matter. Sync later.
- **Follower Counts:** Can lag by minutes.

### Strong Consistency (Required)
- **User Profile:** Editing bio/privacy settings.
- **Post Editing:** Author shouldn't see old text after edit.
- **Blocking:** Blocked user must immediately lose access.

## Security & Privacy

### Data Protection
- **Compliance:** GDPR (Europe), CCPA (California)
- **Encryption:** At rest and in transit (TLS 1.3)
- **Access Control:** "Friends Only" logic must be strictly enforced

### Abuse Prevention
- **Rate Limiting:** Prevent bot spam
- **Content Moderation:** AI + Human loop for NSFW/Hate speech
- **Account Takeover:** Anomaly detection (login location changes)

## Reliability

### Data Durability
- **Zero Data Loss:** Posts and photos are user memories.
- **Replication:** Multi-region databases (3 replicas min).
- **Soft Deletes:** Users "delete" posts, but we archive for X days (recovery/legal).

## Social-Specific Requirements

### Feed Freshness
- New content should propagate to 99% of followers within 1 minute.
- Celebrity posts shouldn't clog the system (Thundering Herd problem).

### Adaptive Quality
- Serve different image/video resolutions based on user bandwidth (2G vs 5G).

## Output Checklist

✔ **Performance:** Aggressive latency targets (<200ms)  
✔ **CAP Choice:** AP (Availability > Consistency)  
✔ **Scalability:** Handle billion-scale interactions  
✔ **Reliability:** Zero data loss for user content  
✔ **Security:** Strict privacy controls (Friends Only)
