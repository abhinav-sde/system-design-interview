# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Rich Text Storage and Email Burst

## Rich Text Storage: Block-Based Content

Storing HTML (`<p>Hello<b>World</b></p>`) is brittle (Hard to convert to Mobile Native, Hard to strip styles).
**Solution:** JSON Block Protocol (e.g., Editor.js / Notion API).

```json
{
  "blocks": [
    {
      "type": "header",
      "data": { "text": "Chapter 1", "level": 1 }
    },
    {
      "type": "image",
      "data": { "url": "s3://...", "caption": "A sunset" }
    },
    {
      "type": "paragraph",
      "data": { "text": "It was a dark night..." }
    }
  ]
}
```
**Pros:**
- **Sanitization:** Easy (whitelist block types).
- **Rendering:** Can render to React Component on Web, SwiftUI View on iOS, MJML for Email.

## Email Fan-out (The Thundering Herd)

**Problem:** Sending 1M emails.
**Naive:** Loop 1M times. Fails/Times out.

**Optimization:**
1. **Segmentation:** Split 1M list into 1000 chunks of 1000 users.
2. **Queue:** Push 1000 jobs to SQS.
3. **Dedicated IPs:** Warm up IP reputation. If we send too fast, Gmail throttles us.
4. **Rate Limiter:** Token Bucket globally. "Max 1000 emails/sec".
5. **Personalization:** Template injection (`Hi {{Name}}`). Done at worker level.

## Full Text Search

**Elasticsearch Integration:**
- Database Sync: CDC (Change Data Capture) or Dual Write.
- **Index:** `Title`, `Subtitle`, `BodyText` (Stripped of JSON).
- **Ranking:** Boost `PublishDate`. Old news is less relevant.

## Custom Domains (SSL)

How to serve `blog.alice.com` from our server?
1. Alice updates CNAME `blog` -> `platform.com`.
2. Request hits our Load Balancer. `Host: blog.alice.com`.
3. LB Lookup: `Host` -> `TenantID`.
4. **SSL:** Use Let's Encrypt with wildcard or on-demand certificate generation (Caddy Server / Cloudflare SSL for SaaS).

## Output Checklist

✔ **Schema:** Block-based JSON rationale  
✔ **Distribution:** Bulk email segmentation and rate limiting  
✔ **Search:** Syncing NoSQL content to Elasticsearch  
✔ **Domains:** Handling CNAMEs and dynamic SSL
