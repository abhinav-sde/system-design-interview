# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Feed-Based Social Media Platform (like Facebook, Instagram, Twitter/X)

## Core Use Cases

### User Profile & Graph
- User registration and authentication
- Profile creation (bio, avatar)
- Follow/Friend system (Unidirectional vs Bidirectional)
- Privacy settings (Public/Private/Friends-only)

### Content Creation (Write Path)
- Post text, images, and short videos
- Tag interactions (users, locations, hashtags)
- Edit/Delete posts
- Stories (ephemeral content 24h)

### News Feed (Read Path)
- View aggregated feed of followed users
- Algorithmic ranking (relevance based)
- Pagination (infinite scroll)
- Blended content (friends + recommended + ads)

### Interactions
- Like/React to posts
- Comment sharing and threading
- Share/Repost content
- Save/Bookmark posts

### Notifications
- Push notifications for interactions (likes, comments)
- In-app notification center
- New follower alerts

## Core Features (MVP)

✅ User auth & profiles  
✅ Follow/Unfollow graph  
✅ Create text/image posts  
✅ chronological or simple ranked feed  
✅ Like and Comment  
✅ Basic notifications  

## Optional Features (Nice-to-Have)

⭐ Live streaming  
⭐ Direct messaging (often separate app)  
⭐ Marketplace integration  
⭐ Groups/Communities  
⭐ Verified badges  
⭐ Advanced analytics for creators  
⭐ Polls and events  

## Scope Boundaries

### In Scope
- Core social graph
- News feed generation and delivery
- Content storage and serving
- Interaction metrics (likes/comments)

### Out of Scope
- Real-time chat (handled in Messaging App system)
- Long-form video hosting (handled in Video Platform)
- Comprehensive ad bidding engine (simplified placeholder)
- Complex graph analysis (e.g., "Friend of a friend")

## Example Clarification Questions

**Q1:** Is the graph unidirectional (Twitter/IG) or bidirectional (Facebook/LinkedIn)?  
**A:** Unidirectional (Follow model) - simpler to scale and trendier.

**Q2:** Is the feed chronological or algorithmic?  
**A:** Hybrid. Mostly algorithmic for engagement, but with a "Recent" toggle.

**Q3:** What media types are supported?  
**A:** Text, Images (up to 10), Short Video (up to 60s).

**Q4:** What is the scale?  
**A:** Global scale. 500M DAU. (High read/write ratio).

**Q5:** Do we handle "Celebrity" accounts (100M+ followers)?  
**A:** Yes, system must handle "Justin Bieber" problem (fan-out capacity).

## User Workflows

### Workflow 1: Create Post
```
User → Select Media → Add Caption → Add Tags → 
Post → Upload to CDN → Write to DB → 
Fan-out to Followers' Feeds
```

### Workflow 2: View Feed
```
User → Open App → Get Feed API → 
Retrieve Ranked Post IDs → Hydrate Content → 
View (Scroll) → Load More
```

### Workflow 3: Interaction
```
User → View Post → Tap Like → 
Update Counter → Notify Author → 
Update Recommendation Score
```

## Key Challenges specific to Social Media
1.  **Fan-out:** Distributing one post to millions of followers efficiently.
2.  **Ranking:** Scoring billions of potential posts for relevance in ms.
3.  **Celebrity Issues:** Handling users with massive follower counts.
4.  **Feed Freshness:** Ensuring new content appears instantly.

## Output Checklist

✔ **Feature List:** Defined  
✔ **Graph Model:** Follow-based  
✔ **Feed Strategy:** Push vs Pull hybrid  
✔ **Media Scope:** Text/Image/Short Video  
✔ **Clarification Questions:** Answered
