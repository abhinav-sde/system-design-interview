# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for Enterprise Search (like Google Cloud Search, Splunk, Internal Wikis, Slack Search)

## Core Use Cases

### Unified Search
- Search across disparate data sources (Jira, Confluence, Google Drive, Email, Salesforce).
- **Federated Search:** "One box to rule them all".

### Security & Permissions
- **Document Level Security (DLS):** User can *only* see results they have access to.
- Permissions must sync from source (e.g., if removed from Jira group, can't search Jira ticket).

### Content Ingestion
- **Connectors:** Adapters to pull data from API-based SaaS tools.
- **File Parsing:** Extract text from PDF, DOCX, PPTX (OCR if needed).

## Core Features (MVP)

✅ Connectors Framework (Google Drive, Slack, etc.)  
✅ Unified Indexing Pipeline  
✅ RBAC / ACL Filtering (Access Control List)  
✅ Full-Text Search with snippets  
✅ Type filtering ("Only show Docs vs Emails")  

## Optional Features (Nice-to-Have)

⭐ Semantic Search (Vector)  
⭐ OCR for scanned PDFs  
⭐ Enterprise Knowledge Graph (Org chart, Project links)  
⭐ "Best Bet" Curated top results  
⭐ Activity Feed / Recommendations  

## Scope Boundaries

### In Scope
- Internal organization data.
- Structured (DB) and Unstructured (Docs) data.
- Strict security enforcement.

### Out of Scope
- Public web search.
- Log Analytics (Splunk-specific logging features - distinct from Document search, though similar tech). We will focus on **Knowledge Search**.

## Example Clarification Questions

**Q1:** Is this SaaS or On-Prem?  
**A:** SaaS (Multi-tenant). Customer A's data isolated from Customer B.

**Q2:** How strict is security?  
**A:** Paramout. Showing a "CEO Payroll" doc to an Intern is a catastrophic failure.

**Q3:** How fast is indexing?  
**A:** Near real-time desired, but eventual consistency (minutes) is standard for connectors.

**Q4:** What is the variety of data?  
**A:** High variety. Text logs, SQL rows, PDFs, Slack Messages.

## User Workflows

### Workflow 1: Employee Search
```
User logs in (SSO) → Types "Q4 Roadmap"
System checks User Groups [Engineering, View-All]
Query Index with Filter: (content: "Q4 Roadmap" AND acl IN [Engineering, View-All])
Returns Jira Ticket #100 and Google Doc "Roadmap"
```

### Workflow 2: Connector Sync
```
Drive Connector runs (Poll/Push)
Detects changed file "Strategy.docx"
Fetches File → Extracts metadata + ACLs for file
Pushes to Indexing Pipeline
```

## Key Differences from Web Search

| Aspect | Enterprise Search | Web Search |
|--------|-------------------|------------|
| **Access** | Private (ACL enforced) | Public |
| **Scale** | Mil/Billions docs per Tenant | Trillions total |
| **Ranking** | Recency/Type matters | PageRank authority |
| **Ingestion** | APIs/Connectors | Crawling |
| **Structure** | Heterogeneous (Jira != Email) | Homogeneous (HTML) |

## Output Checklist

✔ **Security:** DLS identified as #1 requirement  
✔ **Connectors:** Integration with SaaS apps defined  
✔ **Scope:** Focus on Internal Knowledge Search  
✔ **Difference:** Contrast with Web Search (ACLs)
