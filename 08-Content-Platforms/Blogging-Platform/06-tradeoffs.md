# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Blogging

## 1. Rendering: CSR vs SSR vs SSG

### Option A: SSR (Server Side Rendering)
**Pros:** Great SEO. Up-to-date.
**Cons:** High server load. Slow TTFB (Time to First Byte).

### Option B: SSG (Static Site Generation)
**Pros:** Fastest. Hosted on S3/CDN.
**Cons:** Build times. 100k posts = 2 hour build.
**Verdict:** **ISR (Incremental Static Regeneration)**. Best of both. Static serve, background re-build.

## 2. Storage: HTML vs JSON Blocks

### Option A: Store Raw HTML
**Pros:** Simple.
**Cons:** **XSS Risk**. Hard to restyle later. Hard to convert to Email/App.

### Option B: JSON Blocks - (Chosen)
**Pros:** Platform agnostic. Secure.
**Cons:** Rendering complexity (Need parsers for every client).

## 3. Paywall: Client-Side vs Server-Side

### Option A: Client-Side (CSS Hide)
**Pros:** SEO gets full content.
**Cons:** **Trivial to bypass** (Inspect Element). Loss of revenue.

### Option B: Server-Side (Truncate) - (Chosen)
**Pros:** Secure.
**Cons:** SEO sees only snippet.
**Mitigation:** Schema.org metadata for "Paywalled Content" (Google supports this).

## 4. Email: Build vs Buy

### Option A: Build MTA (Postfix)
**Pros:** No per-email cost.
**Cons:** **Deliverability Hell**. IP reputation management is a full-time job.

### Option B: Buy (SendGrid/SES) - (Chosen)
**Pros:** API simple. High deliverability.
**Cons:** Cost.
**Verdict:** Use SES (Cheap) + Custom IP.

## Output Checklist

✔ **Rendering:** ISR selection rationale  
✔ **Security:** Why CSS Paywalls fail  
✔ **Storage:** HTML vs Block tradeoff detailed  
✔ **Email:** Build vs Buy decision matrix
