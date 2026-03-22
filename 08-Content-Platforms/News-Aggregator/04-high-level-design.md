# Step 4 → High Level Design (HLD)

## Goal
System architecture for Reddit

## Architecture Diagram

```
       ┌───────────────┐
       │ User (Web/App)│
       └───────▲───────┘
               │
      ┌────────▼─────────┐
      │ CDN / cache      │ ◄── Serves Anon/Static feeds
      └────────┬─────────┘
               │
      ┌────────▼─────────┐
      │ API Gateway      │
      └────────┬─────────┘
               │
      ┌────────┴──────────────┬──────────────────┐
      ▼                       ▼                  ▼
┌──────────────┐      ┌──────────────┐    ┌──────────────┐
│ Feed Service │      │ Voting Svc   │    │ Comment Svc  │
│ (Ranking)    │      │ (Counters)   │    │ (Tree Logic) │
└─────┬────────┘      └──────┬───────┘    └──────┬───────┘
      │                      │                   │
┌─────▼────────┐      ┌──────▼───────┐    ┌──────▼───────┐
│ Redis Cluster│      │ Cassandra    │    │ Postgres     │
│ (Hot Lists)  │      │ (Votes Log)  │    │ (Tree Structured)
└──────────────┘      └──────────────┘    └──────────────┘
```

## Component Breakdown

### 1. Comment Service (Relational)
- **Role:** Handles Threading.
- **DB:** Postgres/MySQL. Why? Recursive queries (CTEs) are good for trees. Strong consistency needed.

### 2. Voting Service (High Write)
- **Role:** Ingests upvotes.
- **DB:** Cassandra. Why? Super fast writes.
- **Buffer:** Redis for "Active" posts to prevent DB banging.

### 3. Feed Service (The Calculator)
- **Inputs:** Posts from Subreddits.
- **Process:** Runs ranking algo: $Score = \frac{P - 1}{(T + 2)^G}$.
- **Output:** Stores list of PostIDs in Redis (`r/funny:hot`, `u/steve:home`).

## Data Flows

### Flow: Voting
1. User clicks Upvote on Post X.
2. API calls Voting Svc.
3. Voting Svc writes to Redis Buffer (`PostX_Score++`).
4. Async Worker flushes Redis to Cassandra (Persistent Log).
5. Async Worker triggers **Feed Re-ranking** for Post X.

### Flow: Loading Home Feed
1. User requests `/home`.
2. Feed Service checks Redis: `home_feed:{user_id}`.
3. If miss:
   - Queries User's Subscriptions.
   - Fetches Top 20 from each Subreddit Cache.
   - Merges and Sorts.
   - Returns JSON.
   - Hydrates Redis.

## Output Checklist

✔ **Architecture:** Separation of Feed (Read), Vote (Write), and Comment (Structure)  
✔ **Caching:** Redis heavily used for Hot Feeds  
✔ **Databases:** Polyglot persistence (Postgres for Tree, Cassandra for Votes)  
✔ **Ranking:** Async ranking updates triggered by votes
