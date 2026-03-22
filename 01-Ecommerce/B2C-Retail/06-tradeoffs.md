# Step 6 → Discuss Tradeoffs

## Goal
Differentiate senior engineers from mid-level engineers through architectural decision analysis

## 1. SQL vs NoSQL

### Decision: PostgreSQL (SQL)

**Why SQL?**
✅ **ACID Transactions:** Critical for orders and payments  
✅ **Complex Queries:** JOINs across users, orders, products  
✅ **Data Integrity:** Foreign key constraints  
✅ **Mature Tooling:** Well-understood, reliable  

**When NoSQL?**
- **Product Catalog:** Could use MongoDB for flexible schema
- **Reviews:** DynamoDB for high write throughput
- **Analytics:** Cassandra for time-series data

**Tradeoff:**
- SQL = Consistency + Relationships
- NoSQL = Scalability + Flexibility

**Hybrid Approach:**
- **PostgreSQL:** Users, Orders, Payments
- **MongoDB:** Product Catalog (varying attributes)
- **Redis:** Cache layer

---

## 2. Strong Consistency vs Eventual Consistency

### Inventory Management

**Strong Consistency (Chosen for Inventory)**
```
Prevent overselling → Must have real-time stock count
Use: Database locks (SELECT FOR UPDATE)
Cost: Higher latency, reduced availability
```

**Eventual Consistency (Product Catalog)**
```
Product description updates → Can tolerate brief delay
Use: Async replication, cache invalidation
Benefit: Higher availability, lower latency
```

**Tradeoff Analysis:**

| Component | Consistency Model | Justification |
|-----------|------------------|---------------|
| **Inventory** | Strong | Overselling = bad UX, refunds |
| **Orders** | Strong | Financial accuracy required |
| **Payments** | Strong | Money movement = critical |
| **Product Info** | Eventual | Slight delay acceptable |
| **Reviews** | Eventual | Not time-critical |
| **Analytics** | Eventual | Delayed metrics okay |

**CAP Theorem Application:**
- **Consistency + Partition Tolerance** = Inventory (sacrifice availability during network issues)
- **Availability + Partition Tolerance** = Product Catalog (accept stale data)

---

## 3. Cache Freshness vs Performance

### Redis Caching Strategy

**Write-Through vs Write-Behind**

**Write-Through (Chosen for Products)**
```
Write to DB → Update cache immediately
Pros: Cache always fresh
Cons: Slower writes
```

**Write-Behind**
```
Write to cache → Async DB update
Pros: Faster writes
Cons: Risk of data loss
```

**Cache Invalidation Strategies:**

1. **TTL-Based (Time to Live)**
```
✅ Simple to implement
❌ Might serve stale data before expiry
❌ Cache stampede on expiry
Used for: Product catalog (TTL: 5 min)
```

2. **Event-Based Invalidation**
```
✅ Always fresh data
❌ Complex to implement
❌ Requires event bus
Used for: Inventory updates (Kafka event triggers cache clear)
```

3. **Lazy Loading**
```
✅ Only cache what's accessed
❌ First request is slow (cache miss)
Used for: User profiles
```

**Tradeoff:**
- High freshness = More DB load, slower responses
- High performance = Risk of stale data

**Our Choice:**
- **Hot products:** 5-minute TTL + event invalidation
- **User sessions:** Write-through
- **Search results:** 10-minute TTL

---

## 4. Monolith vs Microservices

### Decision: Microservices Architecture

**Why Microservices?**
✅ **Independent scaling:** Scale inventory service separately during flash sales  
✅ **Technology flexibility:** Use Python for ML recommendations, Go for high-throughput services  
✅ **Fault isolation:** Payment service failure doesn't crash whole app  
✅ **Team autonomy:** Different teams own different services  

**Why NOT Monolith?**
❌ **Single point of failure:** One bug crashes everything  
❌ **Difficult to scale:** Must scale entire app  
❌ **Tech lock-in:** Stuck with one language/framework  
❌ **Slow deployments:** Small change requires full redeploy  

**Tradeoff:**

| Aspect | Monolith | Microservices |
|--------|----------|---------------|
| **Complexity** | Low | High (distributed systems) |
| **Deployment** | Simple | Complex (orchestration needed) |
| **Performance** | Faster (in-process calls) | Slower (network calls) |
| **Debugging** | Easier | Harder (distributed tracing) |
| **Scalability** | Limited | Excellent |
| **Cost** | Lower (less infrastructure) | Higher (more servers, tools) |

**When Monolith Makes Sense:**
- Early startup (MVP phase)
- Small team
- Simple domain
- Limited traffic (<1K RPS)

**Our Case:**
- 10M DAU, 100K peak RPS → Microservices justified
- Complex domain (payments, inventory, search)
- Multiple teams

---

## 5. Synchronous vs Asynchronous Communication

### Inter-Service Communication

**Synchronous (REST API - Used for critical path)**
```
Order Service → Inventory Service (check stock)

Pros:
✅ Immediate response
✅ Simple error handling
✅ Easier debugging

Cons:
❌ Tight coupling
❌ Cascading failures
❌ Higher latency
```

**Asynchronous (Kafka - Used for non-critical path)**
```
Order Created Event → Notification Service

Pros:
✅ Decoupling
✅ Better fault tolerance
✅ Peak load buffering

Cons:
❌ Eventual consistency
❌ Complex error handling
❌ Debugging difficulty
```

**Our Strategy:**

| Operation | Pattern | Reason |
|-----------|---------|--------|
| Check inventory | Sync (REST) | Need immediate answer |
| Process payment | Sync (REST) | Real-time validation |
| Send email | Async (Kafka) | Don't block order flow |
| Update analytics | Async (Kafka) | Not time-critical |
| Update search index | Async (Kafka) | Eventual consistency OK |

---

## 6. Read Replicas vs Sharding

### Database Scaling Strategy

**Read Replicas (Chosen for Users, Products)**
```
1 Master (writes) + 5 Replicas (reads)

Pros:
✅ Simple to implement
✅ Handles read-heavy workload
✅ No application changes

Cons:
❌ Replication lag (eventual consistency)
❌ Single master bottleneck for writes
```

**Sharding (Chosen for Orders)**
```
Shard by user_id (hash-based)

Pros:
✅ Distributed writes
✅ Horizontal scalability
✅ Reduced single DB load

Cons:
❌ Cross-shard queries are expensive
❌ Rebalancing is complex
❌ Application-level routing needed
```

**Our Approach:**

| Database | Strategy | Reason |
|----------|----------|--------|
| **Users** | Read replicas | 90% reads, moderate writes |
| **Products** | Read replicas + cache | Heavy reads, infrequent writes |
| **Orders** | Sharding (by user_id) | High write volume |
| **Inventory** | Master-Master | Need write scalability + HA |

---

## 7. CDN vs Origin Server

### Static Asset Delivery

**CDN (CloudFlare - Chosen)**
```
Pros:
✅ Lower latency (edge locations)
✅ Reduced origin load
✅ DDoS protection
✅ SSL termination

Cons:
❌ Cost (bandwidth charges)
❌ Cache invalidation complexity
❌ Debugging harder
```

**Our CDN Strategy:**
- **Images/Videos:** CDN (90% traffic reduction)
- **HTML:** CDN with short TTL (30 sec)
- **API:** No CDN (dynamic)

**Cost Analysis:**
```
Origin bandwidth: 2 GB/sec × $0.09/GB = $180/sec
CDN (80% cache hit): 0.4 GB/sec × $0.02/GB = $8/sec
Monthly savings: ~$500K
```

---

## 8. Pessimistic vs Optimistic Locking

### Inventory Concurrency Control

**Pessimistic Locking (Chosen for Inventory)**
```sql
SELECT * FROM inventory WHERE product_id = 'ABC' FOR UPDATE;
UPDATE inventory SET quantity = quantity - 5 WHERE product_id = 'ABC';
COMMIT;

Pros:
✅ Prevents overselling
✅ Guaranteed consistency

Cons:
❌ Reduced concurrency
❌ Potential deadlocks
❌ Lower throughput
```

**Optimistic Locking**
```sql
SELECT quantity, version FROM inventory WHERE product_id = 'ABC';
UPDATE inventory SET quantity = 45, version = version + 1 
WHERE product_id = 'ABC' AND version = 7;
-- If affected = 0, retry

Pros:
✅ Higher concurrency
✅ Better performance

Cons:
❌ Retry logic needed
❌ Can fail under high contention
```

**Our Choice:**
- **Inventory:** Pessimistic (correctness > performance)
- **Cart:** Optimistic (user can retry)

---

## 9. Push vs Pull for Notifications

**Push (WebSockets - Chosen for real-time)**
```
Pros:
✅ Instant updates
✅ Better UX

Cons:
❌ Persistent connections (resource-heavy)
❌ Complex scaling
```

**Pull (Polling)**
```
Pros:
✅ Simpler implementation
✅ Easier scaling

Cons:
❌ Delayed updates
❌ Wasted requests
```

**Our Strategy:**
- **Order Status:** Push (WebSocket)
- **Promotions:** Email (batch, scheduled)

---

## 10. Vertical vs Horizontal Scaling

**Horizontal Scaling (Chosen)**
```
Add more servers

Pros:
✅ No downtime
✅ Better fault tolerance
✅ Cost-effective (commodity hardware)

Cons:
❌ Distributed complexity
```

**Vertical Scaling**
```
Bigger servers

Pros:
✅ Simpler architecture

Cons:
❌ Downtime for upgrades
❌ Hardware limits
❌ Expensive
```

---

## Summary: Key Decisions

| Decision | Choice | Primary Reason |
|----------|--------|----------------|
| **Database** | PostgreSQL (SQL) | ACID, relationships |
| **Cache** | Redis | Speed + flexibility |
| **Queue** | Kafka | High throughput |
| **Architecture** | Microservices | Scale + isolation |
| **Communication** | Sync + Async hybrid | Right tool per use case |
| **Scaling** | Horizontal | Cost + reliability |
| **Inventory** | Strong consistency | Prevent overselling |
| **CDN** | Yes | Cost + performance |

## Output Checklist

✔ **Tradeoffs Analyzed:** Complete  
✔ **Decisions Justified:** Documented  
✔ **Alternative Approaches:** Considered
