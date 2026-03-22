# Step 4 → High Level Design (HLD)

## Goal
System architecture for Publishing Platform

## Architecture Diagram

```
       ┌───────────────┐        ┌───────────────┐
       │ Author        │        │ Reader        │
       └───────▲───────┘        └───────▲───────┘
               │                        │ HTML
      ┌────────▼─────────┐      ┌───────▼───────┐
      │ CMS API          │      │ CDN (Edge)    │
      │ (Write Svc)      │      │ (Cache)       │
      └────────┬─────────┘      └───────┬───────┘
               │                        │
      ┌────────▼─────────┐      ┌───────▼───────┐
      │ Content DB       │      │ Render Svc    │
      │ (Mongo/Postgres) │      │ (Next.js/SSR) │
      └────────┬─────────┘      └───────▲───────┘
               │                        │
      ┌────────▼─────────┐      ┌───────▼───────┐
      │ Event Bus        │──────► Paywall Svc   │
      │ (Kafka)          │      │ (Check Access)│
      └────────┬─────────┘      └───────────────┘
               │
      ┌────────▼─────────┐
      │ Email Worker     │
      │ Cluster          │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐
      │ MTA / SES        │─────► [Sent to User Inbox]
      └──────────────────┘
```

## Component Breakdown

### 1. CMS API (Write)
- **Role:** Handles drafts, versioning, image uploads.
- **Storage:**
  - **Text:** Document Store (MongoDB) for flexible JSON blocks.
  - **Images:** S3.

### 2. Rendering Service (Read)
- **Role:** Converts JSON -> HTML.
- **Strategy:** Incremental Static Regeneration (ISR).
  - Serve Cached Page.
  - Background: Re-fetch data, Re-render, Update Cache.

### 3. Paywall Service (Edge Middleware)
- **Role:** Auth check.
- **Logic:**
  - `cookie` -> `user_session`.
  - `post_id` -> `is_premium`.
  - If (Premium && !Subscribed): Return "Snippet" + Upsell.
  - If (Free || Subscribed): Return Full Content.

### 4. Email Pipeline
- **Trigger:** Topic `PostPublished`.
- **Worker:**
  - Fetch Subscribers (1M list).
  - Render Email Template.
  - Send to MTA (Mail Transfer Agent).

## Data Flows

### Flow: Publish Post
1. Author sends JSON content.
2. CMS saves to DB. Returns "Published".
3. CMS emits event: `PostID: 123`.
4. **Render Svc** pre-warms cache.
5. **Email Worker** starts batching process.

### Flow: Reader View
1. Reader requests `user.com/post-1`.
2. CDN Check.
   - **Hit:** Return HTML.
   - **Miss:** Call Origin (Render Svc).
3. Render Svc generates HTML, tags with `Cache-Control: s-maxage=3600`.
4. Returns to CDN.

## Output Checklist

✔ **Architecture:** CMS (Write) vs Render (Read) separation  
✔ **Edge Logic:** Paywall enforcement at edge/middleware  
✔ **SSR:** Next.js/ISR integration  
✔ **Email:** Async worker pipeline
