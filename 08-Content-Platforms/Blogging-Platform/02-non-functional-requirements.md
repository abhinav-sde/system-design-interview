# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Medium/Substack-like Service

## Performance Requirements

### Latency
- **Page Load:** < 1s (LCP - Largest Contentful Paint). Text is lightweight, should be instant.
- **Search:** < 500ms.
- **Email:** 1M emails delivered within 30 mins.

### Throughput
- **Read:** High. Viral posts can get 100k req/sec. caching is key.
- **Write:** Low. People write slower than they read.

## Scalability

### Cache Efficiency
- **Hit Ratio:** Should be > 98%. Blog posts change rarely.
- **Invalidation:** Must be fast. If I fix a typo, I want it gone immediately.

## Availability

### Uptime
- **Target:** 99.99%.
- **Static Fallback:** Even if DB is down, CDN should serve stale content. "Always Online" reading experience.

## Reliability

### Data Integrity
- **Drafts:** Auto-save every 5s. Never lose work.
- **Emails:** Reliable delivery key. Don't drop newsletters.

## Efficiency

### Cost
- **Bandwidth:** Text is cheap. Images are the cost center. Optimize via Image CDN (WebP/AVIF).
- **Execution:** Use Static Site Generation (SSG) or Incremental Static Regeneration (ISR) to minimize server CPU.

## Security

### XSS Prevention
- **Sanitization:** Content is "User Generated HTML". Dangerous. Strict sanitizer needed.
- **Custom Domains:** SSL management for `user.com`.

## Output Checklist

✔ **Caching:** 98% hit ratio requirement via CDN  
✔ **Reliability:** Auto-save drafts mandatory  
✔ **Security:** XSS Sanitization for UGC HTML  
✔ **Performance:** Email delivery SLA defined
