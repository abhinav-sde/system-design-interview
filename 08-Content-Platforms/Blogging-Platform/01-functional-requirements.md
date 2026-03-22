# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Blogging / Newsletter Platform (like Medium, Substack, WordPress)

## Core Use Cases

### Author Facing
- **Write:** Rich Text Editor (WYSIWYG/Markdown). Images, Embeds.
- **Publish:** Schedule posts.
- **Monetize:** Paywalls, Paid Subscriptions.
- **Analytics:** Read ratio, Source tracking.

### Reader Facing
- **Read:** Great typography, Fast load.
- **Subscribe:** Email and Push notifications.
- **Interact:** Highlight text, Comment, Clap/Like.

## Core Features (MVP)

✅ Content Management System (CMS) - Drafts/Versions  
✅ Rendering Engine (HTML Generation)  
✅ Distribution Engine (Email Newsletters)  
✅ Payment Gateway Integration (Stripe)  
✅ Social Graph (Follow Authors)  

## Optional Features (Nice-to-Have)

⭐ Custom Domains (`blog.user.com`)  
⭐ SEO Tools  
⭐ Collaborative Editing (Multi-author)  
⭐ Recommendation Network (Internal discovery)  

## Scope Boundaries

### In Scope
- Long-form text content.
- High-volume email delivery (Newsletter).
- Hybrid Access Control (Free vs Premium content).

### Out of Scope
- Ad Network management (like AdSense).
- Video hosting (We assume embeds).

## Example Clarification Questions

**Q1:** Static vs Dynamic?  
**A:** Content is read-heavy. Should be heavily cached (Static-like), but dynamic elements (User Login, Paywall status) need check.

**Q2:** Newsletter scale?  
**A:** "Morning Brew" style. 1 Million emails sent at 8:00 AM. Burst throttle needed.

**Q3:** Formatting?  
**A:** Structured content (JSON blocks), not just raw HTML blob, to support multi-platform (App/Web/Email).

**Q4:** Scale?  
**A:** 100M Readers. 1M Writers.

## User Workflows

### Workflow 1: Publishing
```
Author hits Publish.
System converts JSON Draft -> HTML.
System invalidates CDN Cache.
System queues "Send Email to Subscribers" Job.
```

### Workflow 2: Reading
```
Reader visits URL.
Edge Function checks:
 IF (Is_Premium_Post AND User_Not_Paid) -> Show Paywall.
 ELSE -> Serve Content.
```

## Key Challenges specific to Blogging
1.  **Rendering:** Formatting must look good on Web, Mobile, and Email clients (Outlook is terrible at HTML).
2.  **Delivery:** Sending 1M emails quickly without getting blacklisted.
3.  **SEO:** Server Side Rendering (SSR) is mandatory.

## Output Checklist

✔ **Format:** Structured Block JSON (Editor.js style) requirement  
✔ **Distribution:** Newsletter burst sending challenge  
✔ **Access:** Paywall logic at Edge  
✔ **Rendering:** SSR for SEO
