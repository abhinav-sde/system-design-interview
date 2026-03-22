# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Index, Crawler, and Ranking

## Data Structures

### 1. Inverted Index (The Dictionary)
Maps `TermID` -> `List<DocID>`.

```cpp
// Logical View
"apple": [
  { docId: 101, freq: 5, positions: [10, 45, 99] },
  { docId: 550, freq: 2, positions: [5] },
  ...
]
```

**Physical Implementation (Skip List / Block Compression):**
To make intersection fast (`apple AND pie`), we need to skip ahead.

```text
[101, 550, 700, 900, 1200, ...]
 ^         ^         ^
Skip Ptrs: [101, 700, 1200]
```

### 2. URL Frontier (The Queue)
Priority Queue for Crawler.

```json
{
  "queue_high_priority": ["cnn.com", "bbc.co.uk"], // News/Freq update
  "queue_low_priority": ["old-blog.com"],
  "seen_bloom_filter": "0101101...", // Bitset to check existence
  "politeness_heap": { 
     "cnn.com": "next_allowed_time: 12:00:05" 
  }
}
```

## Algorithms

### 1. BM25 (Relevance Score)
Improved TF-IDF. Used inside Shards.
```python
def score(doc, query):
    s = 0
    for term in query:
        tf = term_freq(term, doc)
        idf = inv_doc_freq(term)
        # BM25 Saturation logic:
        # TF doesn't grow linearly (100 times 'apple' != 100x relevance)
        s += idf * ((tf * (k1 + 1)) / (tf + k1 * (1 - b + b * len(doc)/avg_len)))
    return s
```

### 2. PageRank (Document Authority)
Calculated Offline via MapReduce.
`PR(A) = (1-d) + d * Sum(PR(Inbound) / OutDegree(Inbound))`

### 3. Faceted Search (Tries) for Autocomplete
Trie (Prefix Tree) storing top queries.
```text
      f
     / \
    a   o
   /     \
  c(10)   o(5)
 /
e(facebook)
```

## Crawler Implementation (Worker)

```python
class CrawlerWorker:
    def process_url(self, url):
        # 1. DNS Resolution (Cached)
        ip = self.dns_cache.get(url.domain)
        
        # 2. Politeness Check
        if not self.politeness.can_fetch(ip):
            self.frontier.requeue(url)
            return

        # 3. Fetch
        try:
            html = http_client.get(url, timeout=5s)
        except:
            return

        # 4. Check Hash (Content Dedup)
        content_hash = md5(html)
        if self.dedup_store.exists(content_hash):
            return

        # 5. Save & Parse
        self.doc_store.save(url, html)
        links = self.parser.extract_links(html)
        
        # 6. Push new links
        for link in links:
            if not self.seen_filter.has(link):
                self.frontier.add(link)
```

## Index Construction (MapReduce)

**Phase 1: Tokenize & Map**
input: `Doc1: "apple pie"`
output: `(apple, 1), (pie, 1)`

**Phase 2: Shuffle**
Group by Term.
input: `(apple, [1, 5, 99])`

**Phase 3: Reduce (Build Posting List)**
Sort DocIDs, apply compression (Delta Encoding).
`[1, 5, 99] -> [1, +4, +94]`

## Output Checklist

✔ **Index Structure:** Inverted Index with Skip pointers  
✔ **Crawler Logic:** Politeness + Dedup logic  
✔ **Ranking Math:** BM25 formula explained  
✔ **MapReduce:** Index build pipeline  
✔ **Autocomplete:** Trie structure
