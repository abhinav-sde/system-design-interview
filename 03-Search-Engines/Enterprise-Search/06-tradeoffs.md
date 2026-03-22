# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Enterprise Search

## 1. Permission Sync: Push vs Pull

### Option A: Pull (Scheduled Sync)
*Mechanism:* Every 15 mins, crawl AD/Okta for group changes.
**Pros:** Simple.
**Cons:** **Security Hole**. If Bob is fired at 10:00, he can still search until 10:15.

### Option B: Push (Webhook/Event) - (Chosen)
*Mechanism:* Source (Okta) pushes "User Removed" event -> Search System updates cache instantly.
**Pros:** Secure.
**Cons:** Requires event-driven architecture.

## 2. Index Structure: Verified vs Unverified

### Option A: One Big Index
**Pros:** Simple query.
**Cons:** Queries slow down if one tenant has huge data.

### Option B: Index per Tenant (Chosen for Large Scale)
**Pros:** Isolation. Custom analyzers (Medical customer vs Legal customer).
**Cons:** DevOps heavy (Managing 10k indices).
*Strategy:* Shared index for small customers, Dedicated for large.

## 3. Connector Architecture: Central vs Agent

### Option A: Central Cloud Connectors
*Mechanism:* Cloud service connects to API (Salesforce).
**Pros:** Easy management.
**Cons:** Can't reach On-Premise data (Firewall).

### Option B: On-Prem Agent (Chosen)
*Mechanism:* Customer runs Docker container inside their network. Pushes data out.
**Pros:** Can index internal Jira/Confluence.
**Cons:** Agent updates/monitoring is hard.

## 4. Relevance: Recency vs Authority

### Decision: Recency dominant
- In Enterprise, "PageRank" has simpler meaning.
- **Problem:** "Old Policy Doc" links to "New Policy Doc". Old doc has more links.
- **Fix:** Heavy decay function on creation date. `Score = Relevance * (1 / (Now - DocDate))`.

## 5. Security Filtering: Index-Time vs Query-Time

### Option A: Index-Time (Denormalize) - (Chosen)
*Mechanism:* Store `[group_a, group_b]` inside the Document.
**Pros:** Fast Query.
**Cons:** **Refind Limit**. If `group_a` is renamed or split, must re-index MILLIONS of docs.

### Option B: Query-Time (Join)
*Mechanism:* Store `doc_id -> acl_id`. Join at query time.
**Pros:** Easy group changes.
**Cons:** Joins are slow/impossible in Lucene/ES.
*Verdict:* Must accept re-indexing cost for query speed.

## Output Checklist

✔ **Permissions:** Push vs Pull security implications  
✔ **Isolation:** Multi-tenancy index strategy  
✔ **Deployment:** Cloud vs On-Prem Agent  
✔ **Re-indexing:** The cost of Index-Time ACLs discussed
