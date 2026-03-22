# Step 4 → High Level Design (HLD)

## Goal
System architecture for Product Search (Elasticsearch based)

## Architecture Diagram

```
       ┌───────────────────────────────┐
       │     Frontend (Web/Mobile)     │
       └──────────────▲────────────────┘
                      │
       ┌──────────────▼────────────────┐
       │        API Gateway            │
       │    (Rate Limit, Auth)         │
       └──────────────┬────────────────┘
                      │
    ┌─────────────────▼─────────────────┐        ┌──────────────┐
    │          Search Service           │◄───────┤  Analytics   │
    │      (Query parsing, Ranking)     ├───────►│   Logging    │
    └─────────────────┬─────────────────┘        └──────────────┘
                      │
           ┌──────────┴──────────┐
           │   Search Cluster    │  (Elasticsearch / Solr)
           │ (Sharded & Repl)    │
           └──────────▲──────────┘
                      │
                      │ (NRT Updates)
           ┌──────────┴──────────┐
           │      Indexer        │  (Kafka Consumer)
           └──────────▲──────────┘
                      │
            ┌─────────┴─────────┐
            │   Kafka (Updates) │
            └─────────▲─────────┘
                      │
           ┌──────────┴──────────┐
           │  Product Service    │  (Source of Truth)
           │   (SQL / NoSQL)     │
           └─────────────────────┘
```

## Component Breakdown

### 1. Search Service (Orchestrator)
- **Query Understanding:** "Red dress" -> `Category:Dress` AND `Color:Red`.
- **Search Request:** Constructs Elasticsearch JSON query (DSL).
- **Post-Processing:** Formats response, adds "Sponsored" items.
- **Personalization:** Injects User vector/preferences.

### 2. Search Cluster (The Engine)
- **Technology:** Elasticsearch / OpenSearch / Solr.
- **Function:** Stores Inverted Index (Text) and Doc Values (Sorting/Aggregations).
- **Operations:**
  - `Match`: Text relevance.
  - `Filter`: Exact match (Price < 100, Brand = Nike).
  - `Aggregation`: Facet counts (Brand: Nike(50), Adidas(30)).

### 3. Indexing Pipeline (Near Real-Time)
- **Source:** Product Service (PostgreSQL/DynamoDB).
- **Trigger:** CDC (Change Data Capture) or Event Bus (Kafka).
- **Processor:**
  - Denormalize data (Join Brand Name, Category Path).
  - Calculate Metrics (Sales Velocity, Margin).
  - Push to Elasticsearch.

### 4. Analytics Service (Feedback Loop)
- Tracks: Click-Through Rate (CTR), Conversion Rate (CVR), Zero-result queries.
- **Feedback:** Updates "Popularity Score" in Indexer to boost selling items.

## Data Flows

### Flow: Search Query
1. User searches "Gaming Laptop".
2. **Search Service** parses query: "Gaming" matches Category, "Laptop" matches Category.
3. Constructs Query:
   ```json
   {
     "bool": {
       "must": [{ "match": { "title": "Gaming Laptop" }}],
       "function_score": { "field_value_factor": { "field": "sales_rank" }}
     }
   }
   ```
4. **Cluster** executes query across shards.
5. Returns Hits + Aggregations (Facets).
6. **Search Service** merges Sponsored Ads.
7. Returns to User.

### Flow: Price/Stock Update
1. Warehouse System updates stock for SKU-X: 0.
2. Product DB Updated.
3. **Kafka** emits `ProductUpdated { id: X, stock: 0 }`.
4. **Indexer** consumes, transforms to ES Update.
5. Sends `POST /_update/X { doc: { "in_stock": false }}` to Cluster.
6. **Refresh:** Within 1 second, item is hidden/demoted.

## Advanced Rankings

### Learn to Rank (LTR)
- Model trained on features: `TitleMatchScore`, `Price`, `UserHistory`, `ProductRating`.
- **Offline:** Train model (XGBoost/LambdaMART).
- **Online:** Re-rank top 500 results using model (Rescoring).

## Output Checklist

✔ **Architecture:** Decoupled Indexing (Kafka) and Searching  
✔ **Engine:** Lucene-based (ES/Solr) chosen  
✔ **Feedback Loop:** Analytics driving ranking  
✔ **Updates:** NRT (Near Real-time) flow via CDC  
✔ **Logic:** Query expansion/Translation layer
