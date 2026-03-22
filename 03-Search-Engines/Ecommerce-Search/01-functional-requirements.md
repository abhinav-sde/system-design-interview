# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for Ecommerce Search (Like Amazon, Walmart, Shopify)

## Core Use Cases

### Search & Discovery
- **Text Search:** "Blue Nike Running Shoes"
- **Filtering (Facets):** Filter by Size, Color, Brand, Price Range, Avg Review.
- **Sorting:** Price Low-High, Newest, Avg Customer Review.

### Product Indexing
- **Structured Data:** Handle attributes (CPU speed, Shirt size) vs unstructured text (Description).
- **Inventory Awareness:** Don't show out-of-stock items (or rank lower).
- **Price Updates:** Reflect dynamic pricing instantly.

### Business Logic
- **Personalization:** Boost brands user likes.
- **Merchandising:** Manual boosts ("Promote Winter collection").
- **Sponsored Results:** Ads mixed with organic results.

## Core Features (MVP)

✅ Keyword Search  
✅ Faceted Navigation (Aggregations)  
✅ Sorting & Pagination  
✅ Autocomplete with thumbnails  
✅ Spell check / Fuzzy search  
✅ Real-time Stock sync  

## Optional Features (Nice-to-Have)

⭐ Semantic Search (Vector embeddings)  
⭐ "People also bought" (Recommendations)  
⭐ Image Search (Visual lookup)  
⭐ Personalized Ranking  
⭐ Geo-based availability (Prime Now)  

## Scope Boundaries

### In Scope
- Product Catalog Indexing
- Query Processing with Filters
- Ranking based on sales velocity/relevance
- Facet generation

### Out of Scope
- Checkout/Payment processing
- Detailed User Review texts (just use aggregate score)
- Web crawling (Data comes from internal PIM system)

## Example Clarification Questions

**Q1:** How many products?  
**A:** 100 Million SKU (Amazon scale).

**Q2:** How fast must price/inventory updates be?  
**A:** Near real-time (< 1 minute). Bad UX to click "Buy" on OOS item.

**Q3:** Is it just text match?  
**A:** No, ranking heavily relies on "Sales Velocity" and "Conversion Rate", not just BM25.

**Q4:** Do we support multi-language?  
**A:** Yes, store-fronts in EN, ES, FR.

## User Workflows

### Workflow 1: User Search with Filters
```
User types "Laptop" → Results appear
User clicks "Brand: Dell" → Results update
User clicks "RAM: 16GB" → Results update
User changes Sort "Price: Low to High" → Results re-order
```

### Workflow 2: Indexing Updates
```
Warehouse System: "SKU-123 stock changed 5 -> 0"
Msg Queue → Indexer → Update Document "is_available: false"
Search Results: SKU-123 disappears or drops rank.
```

## Key Differences from Web Search

| Aspect | Ecommerce Search | Web Search |
|--------|------------------|------------|
| **Structure** | Highly Structured (JSON) | Unstructured (HTML) |
| **Goal** | Conversion (Buy) | Information (Click) |
| **Ranking** | Business metrics (Sales, Price) | Authority (Links) |
| **Filters** | Crucial (Facets) | Minimal (Time, Type) |
| **Accuracy** | 100% Recall required (Inventory) | Top 10 matters most |

## Output Checklist

✔ **Facets:** identified as critical core feature  
✔ **Inventory:** Real-time requirements noted  
✔ **Structured Data:** Focus on attributes over pure text  
✔ **Ranking:** Business metrics (Sales Velocity) vs TF-IDF
