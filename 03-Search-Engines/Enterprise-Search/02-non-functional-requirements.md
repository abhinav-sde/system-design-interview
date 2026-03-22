# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Enterprise/Internal Search

## Security Requirements (Critical)

### Access Control
- **Early Binding:** Filter results *during* query execution.
- **Late Binding:** Filter results *after* retrieval (Risky pagination, performant).
- **Requirement:** System MUST honor source permissions (Mirror ACLs).

### Compliance
- **SOC2 / HIPAA:** Data handling standards.
- **Audit Logs:** Every search and click must be logged ("Who searched for 'salary'?").

## Performance Requirements

### Latency
- **Query:** < 1 second. (Slower than web search due to ACL filters).
- **Indexing Lag:** < 5-10 minutes from creation in Source (e.g., Jira) to Searchable.

## Scalability

### Integration Scale
- Support 100+ different Data Sources.
- Handle Throttling/Rate Limits of external APIs (e.g., Salesforce API limits).

### Tenant Isolation
- **Logical Isolation:** Filter by `tenant_id`.
- **Physical Isolation:** Dedicated indexes/shards for massive customers.

## Data Consistency

### ACL Propagation
- If permissions change in Source, search must reflect this ASAP.
- *Scenario:* User is removed from "Confidential Project". Search *must* stop showing those docs immediately.

## Extensibility

### Custom Connectors
- Framework must allow customers to write their own SDK connectors for internal tools.

## Reliability

### Connectivity
- System must handle "Source Down" gracefully (e.g., If Jira API is down, pause sync, don't crash).
- Retry policies with Exponential Backoff.

## Ranking & Relevance

### Recency Bias
- Internal docs rot quickly. Recent docs should rank higher.
- **Personalized:** Docs authored by my team rank higher.

## Output Checklist

✔ **Security:** strict ACL enforcement and Audit logging  
✔ **Latency:** Higher budget allocated for Security checks  
✔ **Integration:** API Rate limiting handling  
✔ **Consistency:** Permission change propagation speed
