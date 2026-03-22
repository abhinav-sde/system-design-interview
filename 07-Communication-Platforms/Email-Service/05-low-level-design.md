# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Storage and Spam/Auth mechanisms

## Data Layout (Storage Optimization)

**Problem:** Filesystem inodes run out if we store billions of tiny 2KB emails as individual files.
**Solution:** **Packfiles** (Similar to Git or Facebook Haystack).
- Concatenate small emails into one large 1GB physical file.
- **Metadata DB** points to `(FileID, Offset, Length)`.

**Schema:**
```sql
CREATE TABLE email_metadata (
    user_id BIGINT,
    folder_id INT, -- 0=Inbox, 1=Sent, 2=Trash
    email_id UUID,
    subject VARCHAR(255),
    is_read BOOLEAN,
    received_at TIMESTAMP,
    body_ref_key TEXT, -- Pointer to Blob Store
    PRIMARY KEY (user_id, folder_id, received_at DESC)
);
```

## Email Authenticity (DMARC/SPF/DKIM)

To prevent spoofing (Someone sending as `@gmail.com` from a random IP):

1.  **SPF (Sender Policy Framework):**
    - DNS TXT Record: `v=spf1 ip4:1.2.3.4 -all`.
    - Receiver checks: "Is the sending IP 1.2.3.4 listed in domain's DNS?"
2.  **DKIM (DomainKeys Identified Mail):**
    - Sender Encrypts Hash(Header) with Private Key. Adds to Header.
    - Receiver decrypts with Public Key (from DNS). Matches Hash.
3.  **DMARC:**
    - Policy: "If SPF or DKIM fail, REJECT the mail."

## Spam Filtering Architecture

**Pipeline:**
1.  **Pre-Data (Connection Phase):**
    - RBL (Real-time Blackhole List) check.
    - Rate Limit check.
    - Reject hard fails.
2.  **Post-Data (Content Phase):**
    - **Fast Path:** Heuristics ("Viagra" in subject).
    - **Slow Path:** ML Model (BERT-tiny).
    - If Score > 90: Reject.
    - If Score > 50: Spam Folder.
    - If Score < 50: Inbox.

## Search Indexing
**Near-Real-Time:**
- When email arrives, push to Kafka `SearchIngest` topic.
- Lucene Worker reads content, tokenizes, adds to Inverted Index shard for `UserID`.
- **Latency constraint:** Email should appear in search results within seconds.

## Output Checklist

✔ **Storage:** Packfile strategy for small object efficiency  
✔ **Auth:** SPF/DKIM/DMARC technical details  
✔ **Spam:** Two-phase filtering (Connection vs Content)  
✔ **Indexing:** Kafka-based search ingestion
