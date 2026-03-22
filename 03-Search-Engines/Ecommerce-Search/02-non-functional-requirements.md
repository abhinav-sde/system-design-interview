# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Product Search

## Performance Requirements

### Latency
- **Query Response:** < 100ms (Faster than web search).
- **Facet Calculation:** < 200ms (Expensive aggregation).
- **Update Latency:** < 5s (Stock status).
- **Autocomplete:** < 50ms.

### Throughput
- **QPS:** 10,000 (Browsing is heavy).
- **Indexing Rate:** High bursts during updates (Price changes).

## Scalability

### Catalog Size
- 100 Million items.
- High churn (New products added, Old deleted).
- Diverse schemas (Laptop has "CPU", Shirt has "Size").

### Traffic Spikes
- **Flash Sales/Black Friday:** System must handle 10x - 50x spikes.
- **Graceful Degradation:** Disable "Personlization" or "Did you mean" logic under load.

## Availability

### Uptime
- **Target:** 99.99% (Downtime directly loses money).
- **Partition Tolerance:** Search can remain available even if Stock updates lag slightly (Eventual consistency acceptable for exact stock count, but critical for OOS status).

## Consistency

### Inventory Consistency
- **Search Index** is eventually consistent.
- **Product Page/Checkout** is strongly consistent (Database).
- *Scenario:* Search says "In Stock" -> Click -> Product Page says "OOS". (Acceptable rare edge case).

## Relevance & Flexibility

### Dynamic Ranking
- System must allow "Boosting" rules without code changes.
- E.g., `Boost(Winter_Coats, 2.0)` during December.

### Flexible Schema
- "Dynamic Mapping" in index core (Elasticsearch/Solr).
- Ability to add new attributes (e.g., "Organic: True") easily.

## Security

### Multi-Tenancy (If Platform)
- If SaaS (Shopify): Tenant A data must never leak to Tenant B search.
- **Attribute Access:** Some fields internal only (Cost Price), others public (Selling Price).

## Reliability

### Index Durability
- If index corrupts, must be able to rebuild from Source of Truth (Product DB) quickly.
- Snapshot/Restore capabilities.

## Output Checklist

✔ **Latency:** Strict <100ms for conversion  
✔ **Spikes:** Black Friday resilience  
✔ **Schema:** Flexible schema requirement  
✔ **Business Consistency:** Tradeoff between Search/Checkout consistency  
✔ **Relevance:** Dynamic boosting NFR
