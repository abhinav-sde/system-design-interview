# Step 4 → High Level Design (HLD)

## Goal
System architecture for Universal Workplace Search

## Architecture Diagram

```
       ┌───────────────────────────────┐
       │      Client (Web/Plugin)      │
       └──────────────▲────────────────┘
                      │
       ┌──────────────▼────────────────┐
       │        Search Gateway         │
       │    (AuthN - SSO / SAML)       │
       └──────────────┬────────────────┘
                      │
    ┌─────────────────▼─────────────────┐       ┌────────────────────┐
    │          Query Service            │◄──────┤ Identity Provider  │
    │      (Applies ACL Filters)        │       │ (Okta / AD / LDAP) │
    └─────────────────┬─────────────────┘       └────────────────────┘
                      │
           ┌──────────┴──────────┐
           │    Search Index     │
           │ (Elastic/OpenSearch)│
           └──────────▲──────────┘
                      │
                      │ (Index Docs + ACLs)
           ┌──────────┴──────────┐
           │  Ingestion Pipeline │ ◄── Document Parsing / OCR
           └──────────▲──────────┘
                      │
            ┌─────────┴─────────┐
            │   Connector Hub   │ ◄── Rate Limit / Scheduler
            └─────────▲─────────┘
                      │
      ┌────────┬──────┴───────┬─────────┐
    ┌─▼─┐    ┌─▼─┐          ┌─▼─┐     ┌─▼─┐
    │Box│    │GDrive│       │Jira│    │Slack│ (External Sources)
    └───┘    └──────┘       └───┘     └─────┘
```

## Component Breakdown

### 1. Connector Hub
- **Poller:** Periodically calls APIs (e.g., `listChanges` in Drive).
- **Webhook Receiver:** Receives real-time push events (e.g., Slack new msg).
- **Rate Limited:** Respects 3rd party API limits.

### 2. Ingestion Pipeline
- **Extraction:** Tika/Textract to pull text from binary files.
- **Identity Mapping:** Maps `jira_user:bob` to `internal_id:u123`.
- **ACL Extraction:** Pulls "Who can see this?". (`groups: [eng, product]`).
- **Enrichment:** NLP (Entity extraction, summaries).

### 3. Identity Provider Sync
- Syncs Group memberships.
- "Bob is in Groups: [Eng, All-Staff]".
- Must be synced frequently to cache user permissions.

### 4. Query Service (Security Layer)
- **Step 1:** Identifies User (`u123`).
- **Step 2:** Fetches User's Groups (`[g1, g2]`).
- **Step 3:** Rewrites Query:
  `UserQuery: "roadmap"` 
  `ActualQuery: "roadmap" AND (allow_users: u123 OR allow_groups: [g1, g2])`.
- **Step 4:** Executes against Index.

## Data Flow: Connectors to Search

### Flow: New Document Created in GDrive
1. User creates "Secret_Project.docx".
2. Google Drive API Trigger/Poll -> **Connector**.
3. Connector fetches:
   - Content: *Binary Stream*
   - Metadata: *Title, Owner*
   - ACLs: *Permissions list*
4. **Pipeline** uses OCR/Tika to extract text.
5. **Pipeline** normalizes ACLs to internal Group UUIDs.
6. Writes to **Elasticsearch**:
   ```json
   {
     "content": "project alpha details...",
     "acl_users": ["u_bob"],
     "acl_groups": ["g_admins"]
   }
   ```

### Flow: Search with Permissions
1. User Bob searches "Project Alpha".
2. Gateway verifies Bob's Token.
3. Query Service looks up Bob's groups: `[g_eng]`.
4. Query sent to ES: `text: "Project Alpha" AND (acl_users: "u_bob" OR acl_groups: "g_eng")`.
5. Result returned (because Bob matches User or Group).

## Output Checklist

✔ **Architecture:** Connectors -> Pipeline -> Index -> Secure Query  
✔ **Security Flow:** Query rewriting with ACLs  
✔ **Identity Sync:** Integration with IdP (Okta/AD)  
✔ **Ingestion:** Tika/OCR integration for binary files
