# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Web Search Engine

## Performance Requirements

### Latency
- **Search Query:** < 500ms (P99).
- **Autocomplete:** < 100ms (P99).
- **Crawl Freshness:**
  - News sites: < 15 mins
  - Popular sites: < 1 day
  - Long tail: < 30 days

### Throughput
- **Query QPS:** 50,000 queries/sec (Average), 100,000 (Peak).
- **Crawl Rate:** 10,000 pages/sec (To keep 10B index fresh).

## Scalability

### Index Size
- Support 50 Billion documents.
- Index size grows linearly with web.
- Must support adding nodes without downtime.

### Storage
- **Row Storage:** Store full HTML for reprocessing (Exabytes).
- **Index Storage:** Compressed Inverted Index (Petabytes).

## Availability

### Uptime
- **Target:** 99.99% (Search is a utility).
- **Graceful Degradation:** If one shard is down, return partial results (e.g., "Showing results from 90% of index").

## Consistency

### Eventual Consistency (Index)
- A new page doesn't need to be searchable instantly.
- "Crawl to Searchable" delay of minutes/hours is acceptable.

### Strong Consistency (Data)
- None required. Web search is inherently eventually consistent.

## Reliability

### Robustness
- **Crawler Traps:** Crawler must not get stuck in infinite loops (calendar links, dynamic param generation).
- **Bad Content:** Parser must handle malformed HTML without crashing.

## Efficiency (Cost)

### Storage Optimization
- Compression is mandatory (PForDelta/Varint encoding).
- Uncompressed index is too expensive to store in RAM.

### Compute Optimization
- **Caching:** Cache top queries (Head) aggressively (80/20 rule).
- **Tiered Index:**
  - **Tier 1 (RAM):** High PageRank docs (Top 10%).
  - **Tier 2 (SSD):** The rest.

## Search Quality

### Relevance
- **Precision:** Top 10 results must be relevant.
- **Recall:** Ideally find all relevant docs (less critical than precision).
- **Diversity:** Don't show 10 pages from the same domain.

## Output Checklist

✔ **Latency:** Strict <500ms target  
✔ **Throughput:** High QPS and Crawl rate  
✔ **Consistency:** Eventual (Crawl delay)  
✔ **Efficiency:** Compression & Tiering highlighted  
✔ **Reliability:** Crawler trap handling
