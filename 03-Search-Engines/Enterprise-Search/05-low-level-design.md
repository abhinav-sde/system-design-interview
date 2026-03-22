# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Security Trimming and Connectors

## Database Schema

### Identity Mapping (Redis/SQL)
Links 3rd party IDs to Internal IDs.

```sql
CREATE TABLE identity_map (
    source_system VARCHAR(50), -- 'jira', 'slack'
    external_id VARCHAR(255),  -- 'jira_bob'
    internal_user_id UUID,     -- 'u_789'
    last_synced TIMESTAMP,
    PRIMARY KEY (source_system, external_id)
);
```

### Document ACL Schema (Elasticsearch)

```json
{
  "mappings": {
    "properties": {
      "doc_id": { "type": "keyword" },
      "title": { "type": "text" },
      "content": { "type": "text" },
      "source": { "type": "keyword" }, // 'gdrive'
      "url": { "type": "keyword" },
      
      // Security Fields
      "allow_users": { "type": "keyword" },
      "allow_groups": { "type": "keyword" },
      "deny_users": { "type": "keyword" }
    }
  }
}
```

## Connector SDK (Python Interface)

```python
class BaseConnector:
    def get_config(self):
        return {"schedule": "every 5m"}

    def fetch_changes(self, last_checkpoint):
        """
        Returns list of changed documents since checkpoint
        """
        pass

    def get_acls(self, doc_id):
        """
        Returns [users, groups] who can see doc_id
        """
        pass

# Example: Slack implementation
class SlackConnector(BaseConnector):
    def fetch_changes(self, last_ts):
        messages = slack_client.history(channel="general", oldest=last_ts)
        return [self._transform(m) for m in messages]
```

## Security Trimming Logic

### Late Binding (Post-Filter) - BAD
```python
# Don't do this!
hits = es.search("roadmap") # Returns 100 hits
valid_hits = []
for hit in hits:
    if user.has_access(hit.id):
        valid_hits.append(hit)
# Problem: User sees page with 2 results instead of 10. Pricing is messed up.
```

### Early Binding (Pre-Filter) - GOOD
```python
def build_secure_query(user_query, user_context):
    # 1. Expand User Context
    groups = ldap.get_groups(user_context.id) # ['eng', 'all']
    
    # 2. Build Filter Clause
    security_filter = {
        "bool": {
            "should": [
                { "terms": { "allow_users": [user_context.id] }},
                { "terms": { "allow_groups": groups }}
            ]
        }
    }
    
    # 3. Combine
    return {
        "query": {
            "bool": {
                "must": [
                    { "match": { "content": user_query }},
                    security_filter 
                ]
            }
        }
    }
```

## Ingestion Pipeline (Golang)

```go
func Worker(job Job) {
    // 1. Download
    fileStream := download(job.Url)
    
    // 2. Extract Text (Tika)
    text := tika.Parse(fileStream)
    
    // 3. Extract NLP Entities
    entities := nlp.Extract(text) // ["Project Apollo", "Q4"]
    
    // 4. Map Permissions
    internalGroups := mapGroups(job.ExternalGroups)
    
    // 5. Index
    es.Index({
        "content": text,
        "entities": entities,
        "allow_groups": internalGroups
    })
}
```

## Output Checklist

✔ **Security:** Early Binding (Pre-filter) query construction  
✔ **Schema:** ACL fields `allow_users`, `allow_groups`  
✔ **SDK:** Connector Interface design  
✔ **Identity:** Identity Map table  
✔ **Pipeline:** Extraction and NLP enrichment flow
