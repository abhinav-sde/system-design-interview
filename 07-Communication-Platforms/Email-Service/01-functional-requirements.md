# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for an Email Service (like Gmail, Outlook, Yahoo Mail)

## Core Use Cases

### User Facing
- **Send Email:** To local users (@gmail) and external users (@yahoo).
- **Read Email:** List inbox, view thread.
- **Search:** Full-text search over GBs of history.
- **Attachments:** Files up to 25MB.
- **Drafts:** Auto-save.

### System Facing
- **Inbound Protocol:** Receive mail from other providers (SMTP).
- **Outbound Protocol:** Send mail to other providers (DNS MX Lookup).
- **Spam Filtering:** Filter malicious/junk mail.
- **Storage:** Immutability (mostly).

## Core Features (MVP)

✅ SMTP Server (Sending/Receiving)  
✅ IMAP/POP3 Support (Legacy Clients)  
✅ Webmail API (JSON for frontend)  
✅ User Database  
✅ Mailbox Storage (NoSQL/Blob)  

## Optional Features (Nice-to-Have)

⭐ Labels/Folders  
⭐ Filters/Rules  
⭐ Snooze  
⭐ Smart Compose (AI)  

## Scope Boundaries

### In Scope
- Core mailing loop.
- Interaction with external worlds (DNS/MX).
- Spam pipeline.

### Out of Scope
- Calendar integration.
- Chat inside email.

## Example Clarification Questions

**Q1:** Protocols?  
**A:** Must support standard SMTP (port 25) for inter-server comms. HTTP for our Web Client.

**Q2:** Latency?  
**A:** Sending is async. It's okay if it takes 10s to arrive. Viewing inbox must be fast (< 200ms).

**Q3:** Consistency?  
**A:** Eventual. If I send an email, it might appear in "Sent" folder on my phone 2s later.

**Q4:** Scale?  
**A:** 1 Billion Users. 10 Billion emails/day.

## User Workflows

### Workflow 1: Sending to External (@yahoo.com)
```
User sends POST /send to API.
API saves to "Outbox Queue".
Worker picks up job.
Worker queries DNS: `MX yahoo.com` -> `mta7.yahoo.com`.
Worker connects via SMTP. Handshakes. Sends payload.
Moves email to "Sent" folder.
```

### Workflow 2: Receiving from External
```
External MTA connects to our SMTP Gateway.
Sends data (DKIM/SPF headers included).
Our Gateway runs Anti-Spam Check.
If Clean -> Writes to "User Mailbox DB".
```

## Key Challenges specific to Email
1.  **Protocol Antiquity:** SMTP is old, chatty, and text-based.
2.  **Reputation:** If we send spam, other providers block our IP. (IP Warm-up).
3.  **Storage Churn:** Metadata updates (Read/Unread status) vs Immutable content.

## Output Checklist

✔ **Protocols:** SMTP/IMAP/HTTP roles defined  
✔ **Interoperability:** MX Record lookup requirement  
✔ **Spam:** Critical pipeline component  
✔ **Storage:** Distinction between Metadata and Body
