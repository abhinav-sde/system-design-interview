# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Schema, Query Construction, and Faceting

## Index Schema (Elasticsearch Mapping)

```json
{
  "mappings": {
    "properties": {
      "product_id": { "type": "keyword" },
      "title": { 
        "type": "text", 
        "analyzer": "english_stemmer" 
      },
      "description": { "type": "text" },
      "category_path": { "type": "keyword" }, // "Electronics/Laptops"
      "price": { "type": "double" },
      "brand": { "type": "keyword" },
      "attributes": { 
        "type": "nested", // Handle array of objects
        "properties": {
           "name": { "type": "keyword" },
           "value": { "type": "keyword" }
        }
      },
      "sales_velocity": { "type": "integer" },
      "created_at": { "type": "date" },
      "embedding_vector": { 
         "type": "dense_vector", 
         "dims": 128 
      }
    }
  }
}
```

## Query Construction (DSL)

### The "All-in-One" Query
Combines Text, Filters, Boosting, and Facets.

```json
{
  "query": {
    "function_score": {
      "query": {
        "bool": {
          "must": [
            { "multi_match": { 
                "query": "iphone case", 
                "fields": ["title^3", "description"] 
            }}
          ],
          "filter": [
            { "term": { "in_stock": true }},
            { "range": { "price": { "lte": 50 }}}
          ]
        }
      },
      "functions": [
        // Boost by Sales
        {
          "field_value_factor": {
            "field": "sales_velocity",
            "factor": 1.2,
            "modifier": "log1p"
          }
        },
        // Boost New Items
        {
          "gauss": {
            "created_at": {
              "scale": "30d",
              "decay": 0.5
            }
          }
        }
      ]
    }
  },
  "aggs": {
    "colors_facet": { "terms": { "field": "color" }},
    "brands_facet": { "terms": { "field": "brand" }},
    "price_stats":  { "stats": { "field": "price" }}
  },
  "from": 0, "size": 20
}
```

## Faceting & Aggregations
How to show "Brand: Apple (50), Samsung (30)"?

- **Implementation:** Columnar Storage (Doc Values).
- Instead of finding "Which docs have Apple", look at Doc 1 -> "Apple".
- Loading Doc Values into memory is fast for counting.

### Handling "Nested" Attributes (e.g., Size: L & Color: Red)
If we flatten attributes: `["Size:L", "Color:Red"]`.
Query "Size:L AND Color:Red" matches a Shirt that is (Size:L, Color:Blue) and (Size:S, Color:Red). **Wrong.**
**Solution:** Use `Nested` documents in Lucene to keep association.

## Indexing Strategy

### Bulk Indexing
Don't index 1 by 1. Latency penalty.
Batch 1000 updates -> Index.
`Latency: 1s` but `Throughput: 10,000 docs/s`.

### Zero-Downtime Reindexing (Alias Swap)
When changing mappings (e.g., add new analyzer):
1. **Index A** is Live (`alias: products`).
2. Create **Index B** (New settings).
3. Pipeline copies data A -> B.
4. Updates going to A are buffered or dual-written.
5. Atomic Swap: `POST /_aliases { remove: products->A, add: products->B }`.
6. Delete A.

## Autocomplete (Edge N-Grams)

**Analyzer:**
Input: "iphone" -> `i, ip, iph, ipho, iphon, iphone`.
Store these tokens.
Query: "iph" matches "iphone".

**Completion Suggester:**
Efficient specialized structure (FST - Finite State Transducer) in memory for "Type-ahead".

## Output Checklist

✔ **Mapping:** Defined types (Keyword, Text, Nested)  
✔ **Query DSL:** `bool`, `function_score`, and `aggs` examples  
✔ **Aggregation:** Explanation of Facet generation  
✔ **Reindexing:** Alias swap strategy for zero downtime  
✔ **Autocomplete:** N-Gram vs Suggester methods
