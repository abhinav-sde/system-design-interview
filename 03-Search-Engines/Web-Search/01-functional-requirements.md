# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Web Search Engine (like Google, Bing, DuckDuckGo)

## Core Use Cases

### User Facing (Query Path)
- **Search:** User enters text query -> System returns 10 relevant URLs.
- **Autocomplete:** Suggestions as user types.
- **Snippets:** Show title, description, and bolded keywords.
- **Spell Check:** "Did you mean..." suggestions.

### System Facing (Ingestion Path)
- **Crawling:** Discover new pages and revisit old ones (URL Frontier).
- **Parsing:** Extract text, links, and metadata from HTML/PDFs.
- **Indexing:** Build efficient structures for fast lookup.
- **Ranking:** Score documents based on relevance (TF-IDF, PageRank) and quality.

## Core Features (MVP)

✅ Web Crawler (Spider)  
✅ URL Frontier (Scheduler)  
✅ Inverted Index Builder  
✅ Query Processor  
✅ Ranking Engine (BM25 + PageRank)  

## Optional Features (Nice-to-Have)

⭐ Image/Video Search  
⭐ Knowledge Graph (Info boxes)  
⭐ News/Freshness boost  
⭐ Personalization (User history)  
⭐ SafeSearch (filtering)  
⭐ Instant Answers (Weather, Calc)  

## Scope Boundaries

### In Scope
- Text-based search on HTML documents.
- English language support (initially).
- Distributed crawling and indexing.
- Relevance ranking.

### Out of Scope
- Deep Web (Hidden behind login).
- Real-time social streams (Twitter firehose logic is distinct).
- Complex semantic understanding (LLM-based answers) - assume standard keyword + ML ranking.
- Ad network integration.

## Example Clarification Questions

**Q1:** How big is the web?  
**A:** Billions of pages. Let's aim to index 10-50 Billion high-quality pages.

**Q2:** How fresh must results be?  
**A:** News sites: minutes. Static sites: weeks.

**Q3:** Do we handle spam?  
**A:** Yes, anti-spam (link farm detection) is critical.

**Q4:** Scale?  
**A:** 1 Billion DAU. 50,000 queries per second (QPS).

## User Workflows

### Workflow 1: User Search
```
User types "best running shoes" → 
Load Balancer → Query Service → 
1. Check Cache
2. If Miss: Send to Index Shards (Scatter-Gather)
3. Rank top 1000 results → Re-rank top 10
4. Return specific snippets
```

### Workflow 2: Crawler Discovery
```
Crawler takes Seed URLs → Fetches Page → 
Extracts Links → Checks "Seen URL" Filter (Bloom Filter) → 
Adds new Links to URL Frontier Queue
```

### Workflow 3: Indexing
```
Raw Content → Parser (Remove HTML tags) → 
Tokenizer (Stemming/Stop-words) → 
Inverted Index Builder → 
Write to Index DB (Sharded)
```

## Key Challenges specific to Search
1.  **Scale:** Storing the petabyte-scale index.
2.  **Latency:** Returning results in < 200ms searching billions of docs.
3.  **Spam:** The web is 90% low quality/spam.
4.  **Updates:** Updating a doc in the index without locking the system.

## Output Checklist

✔ **Components:** Crawler, Indexer, Query Engine defined  
✔ **Scope:** Text-based Web Search  
✔ **Workflows:** Ingestion vs Query paths differentiated  
✔ **Scale:** Billion-page ambition
