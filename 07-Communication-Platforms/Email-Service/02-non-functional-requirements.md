# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Gmail-like Service

## Performance Requirements

### Latency
- **Web UI:** < 200ms loading Inbox.
- **Search:** < 1s to search 10 years of mail.
- **Delivery:** < 1 minute (usually seconds, but retries allowed).

### Throughput
- **Ingress:** High. Many small messages + some large attachments.
- **Egress:** Low (Users read more than send).

## Scalability

### Storage
- **Capacity:** Infinite retention. Users never delete email.
- **Growth:** 1B users * 1GB avg = 1 Exabyte.
- **Tiering:** Old emails are "Cold".

## Availability

### Uptime
- **Target:** 99.99%.
- **Durability:** 11 9s. Email is a system of record.

## Reliability

### Delivery Guarantees
- **At-Least-Once:** Never drop an email.
- **Idempotency:** Do not deliver 2 copies of same email.

## Efficiency

### Cost
- **Attachments:** Deduplicate? (If 10 people receive same PDF).
- **Compression:** Compress text bodies (saves 50%).

## Security

### Anti-Abuse
- **Spam:** Must filter 99% of spam.
- **Malware:** Scan attachments.
- **Auth:** SPF/DKIM/DMARC implementation to prevent spoofing our domain.

## Output Checklist

✔ **Durability:** Infinite retention requirement  
✔ **Availability:** 99.99% target  
✔ **Security:** SPF/DKIM/DMARC mandatory for email providers  
✔ **Search:** <1s latency on large datasets
