# Step 4 → High Level Design (HLD)

## Goal
System architecture for Email Service

## Architecture Diagram

```
      ┌───────────────┐       ┌────────────────────┐
      │  Web Client   │       │ External SMTP Srvr │
      │  (HTTP/JSON)  │       │ (Yahoo/Outlook)    │
      └───────▲───────┘       └──────────▲─────────┘
              │                          │ SMTP (Port 25)
      ┌───────▼───────┐       ┌──────────▼─────────┐
      │  Web Server   │       │  SMTP Gateway (MTA)│
      │  (API)        │       │  (Inbound/Outbound)│
      └───────┬───────┘       └──────────┬─────────┘
              │                          │
      ┌───────▼──────────────────────────▼─────────┐
      │         Core Mail Engine (Router)          │
      └───────┬──────────────────────────┬─────────┘
              │                          │
     ┌────────▼────────┐        ┌────────▼─────────┐
     │ Spam Filter /   │        │ User DB /        │
     │ Virus Scan      │        │ Metadata DB      │
     └─────────────────┘        └────────┬─────────┘
                                         │
                                ┌────────▼─────────┐
                                │ Storage Layer    │
                                │ (Blob + Index)   │
                                └──────────────────┘
```

## Component Breakdown

### 1. SMTP Gateway (MTA)
- **Role:** Handles the noisy, messy world of SMTP.
- **Inbound:** Rate limits IP addresses. Checks DNSBL (Blacklists).
- **Outbound:** Queues mail. Retries on failure (Exponential Backoff).

### 2. Spam Filter Pipeline (Kafka)
- **Role:** Asynchronous analysis.
- **Logic:**
  - Fast Check: SPF/DKIM signature verification.
  - Deep Check: Bayesian Filter on content, URL reputation.

### 3. Metadata DB (SQL/NoSQL)
- **Stores:** Folders, Read/Unread status, Tags.
- **Schema:** `UserID`, `FolderID`, `EmailID`, `Subject`, `Snippet`.

### 4. Storage Layer
- **Blob Store (S3):** Immutable email body + attachments.
- **Search Index (Elastic):** Tokenized content for searching.

## Data Flows

### Flow: Sending Email
1. Web Client POSTs body to API.
2. API saves to **Outbox**.
3. **MTA Worker** picks up job.
4. Resolve `MX yahoo.com`.
5. Connect Port 25. Send.
6. Move to **Sent** folder.

### Flow: Incoming Email
1. MTA accepts connection from Sender.
2. Writes Raw Message to **Temp Queue**.
3. **Spam Service** processes message.
4. If Safe:
   - Parse and store Body to S3.
   - Insert Metadata to User DB ("Inbox").
   - Update Search Index.

## Output Checklist

✔ **Architecture:** MTA vs Web API separation  
✔ **Pipeline:** Spam filter integration  
✔ **Storage:** Split between Metadata, Blob, and Search Index  
✔ **Protocol:** SMTP interaction detailed
