# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a News Aggregator / Social News Site (like Reddit, Hacker News, Digg)

## Core Use Cases

### User Facing
- **Submit:** Post a link or text (Story).
- **Vote:** Upvote/Downvote content.
- **Comment:** Nested threaded discussions.
- **Browse:** View feeds (Top, New, Hot, Personalized).
- **Sub-communities:** Subreddits/Channels.

### System Facing
- **Ranking:** Time-decay algorithms (Hotness score).
- **Moderation:** Automod rules, spam detection.
- **Scraping:** (Optional) Fetch metadata/preview from posted links.

## Core Features (MVP)

✅ Submission System  
✅ Voting Engine (Atomic counters)  
✅ Ranking Engine (Score calculation)  
✅ Nested Comment Tree  
✅ User Karma/Reputation  

## Optional Features (Nice-to-Have)

⭐ Search  
⭐ Awards (Gold/Gifts)  
⭐ Live Threads (Sockets)  
⭐ Media Hosting (Image Uploads - often offloaded to 3rd party like Imgur / User-Generated-Video S3)  

## Scope Boundaries

### In Scope
- Text/Link Aggregation.
- High-concurrency voting.
- Complex ranking math.

### Out of Scope
- Hosting Video (We assume embedded links).
- Chat functionality.

## Example Clarification Questions

**Q1:** Latency for Rank Updates?  
**A:** "Hot" feed should update every few minutes. "Top" feed is slower. Upvote count should appear relatively fast (Eventual Consistency ok).

**Q2:** Depth of Comments?  
**A:** Unlimited nesting. (Reddit style, not Facebook style flat comments).

**Q3:** Traffic Pattern?  
**A:** Read Heavy (99:1). But "Viral" events cause massive Write spikes on specific threads.

**Q4:** Scale?  
**A:** 500M MAU. 50M DAU. 100k posts/day. 10M votes/day.

## User Workflows

### Workflow 1: Posting
```
User submits URL.
System scrapes Title/Image.
Saves to DB.
Initial Ranking Score = 1.
Appears in "New" queue.
```

### Workflow 2: Voting & Ranking
```
User Upvotes Post A.
System increments Vote Count.
System re-calculates "Hot Score" based on (Votes, Time).
Post A moves up in "Hot" Feed.
```

## Key Challenges specific to News Aggregators
1.  **Ranking Physics:** Balancing "Quality" (Votes) vs "Freshness" (Time).
2.  **Thread Rendering:** Reconstructing a deep tree of 10,000 comments efficiently.
3.  **Vote Manipulation:** Detecting botnets spam-voting.

## Output Checklist

✔ **Ranking:** "Hot" vs "Top" distinctions  
✔ **Structure:** Nested commenting requirement  
✔ **Traffic:** Read-heavy but viral write spikes  
✔ **Safety:** Vote manipulation detection
