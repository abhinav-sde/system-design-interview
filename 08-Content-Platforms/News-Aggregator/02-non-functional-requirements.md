# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Reddit-like Service

## Performance Requirements

### Latency
- **Feed Load:** < 200ms (Must feel instant). Pre-computed feeds preferred.
- **Vote Action:** Optimistic UI (Instant), Server ack < 500ms.
- **Ranking Update:** "Hot" lists refresh every 5-10 mins.

### Throughput
- **Read:** Massive. Cached heavily.
- **Write:** High burstiness. (Superbowl Thread = 1000 comments/sec).

## Scalability

### Feeds
- **Global Feeds:** "r/all" computes across all content. Expensive.
- **Custom Feeds:** "Home" is a merge of user's subscriptions.

### Comments
- **Deep Nesting:** Recursion depth kills DB performance. Need specialized schema (Closure Table / Path Enumeration).

## Availability

### Uptime
- **Target:** 99.99%.
- **Degradation:** If specific Subreddit DB shard fails, purely that subreddit is down. Rest of site works. (Partitioning strategy).

## Reliability

### Consistency
- **Votes:** Eventual. If I see 104 votes, and you see 102, it's fine.
- **Comments:** Strong consistency within a thread. If I reply to a comment, it must exist.

## Efficiency

### Caching
- **CDN:** Cache static HTML/JSON for anonymous users (90% of traffic).
- **Edge:** Serve "r/popular" from Edge Locations.

## Security

### Anti-Abuse
- **Vote Manipulation:** Detecting ring-voting.
- **Spam:** Rate limiting new accounts.
- **Shadowbanning:** User can post, but no one else sees it.

## Output Checklist

✔ **Caching:** CDN importance for anonymous traffic  
✔ **Schema:** Challenge of Deep Nesting comments  
✔ **Consistency:** Eventual consistency for counters acceptable  
✔ **Abuse:** Shadowbanning and Vote manipulation
