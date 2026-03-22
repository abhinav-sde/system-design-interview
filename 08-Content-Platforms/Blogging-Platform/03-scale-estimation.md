# Step 3 → Estimate Scale

## Goal
Estimate capacity for Medium

## Storage Estimation

### Posts
- **Count:** 100M posts.
- **Size:** 10KB JSON + 500KB Images (Avg).
- **Total:** 50TB. (Modest).

### Drafts/History
- Version history adds 10x multiplier.
- **Storage:** ~500TB.

## Bandwidth

### Web Traffic
- **Page Views:** 1 Billion / month.
- **Traffic:** 1B * 500KB = 500 PB/month?? No.
- **Image Opt:** Text is small. Images are lazy loaded.
- **Real Traffic:** ~50 PB/month.

### Email Traffic (The Spike)
- **Subscribers:** 10,000 authors with avg 10k subs.
- **Daily Volume:** 100M emails.
- **Throughput:** 100M / 3600s = **27,000 emails/sec** sustained.
- **Cost:** Sending email (SES/SendGrid) is expensive. Self-hosted MTA needed for profit margins?

## Compute

### Rendering
- **ISR:** Re-build page only when requested.
- **Requests:** 1000 page builds/sec (New posts + Edits).
- **Worker Fleet:** Moderate size.

## Output Checklist

✔ **Storage:** 500TB (Relatively small compared to Video)  
✔ **Email:** 27k/sec email throughput is significant  
✔ **Bandwidth:** Image dominance in bandwidth bills  
✔ **Cost:** Email delivery cost factor
