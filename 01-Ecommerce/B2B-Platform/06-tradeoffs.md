# Step 6 → Discuss Tradeoffs

## Goal
Demonstrate senior-level decision reasoning for B2B Platform

## 1. SQL vs NoSQL

### Decision: PostgreSQL (SQL) + MongoDB (Hybrid)

**PostgreSQL for:**
✅ **Transactional Data:** Orders, invoices, payments (ACID required)  
✅ **Relationships:** Companies → Users → Orders  
✅ **Complex Queries:** Reports, analytics with JOINs  
✅ **Data Integrity:** Foreign keys prevent orphaned records  

**MongoDB for:**
✅ **Product Specifications:** Flexible schema (different products have different specs)  
✅ **RFQ Data:** Varying specification requirements  
✅ **Document Storage:** Technical documents metadata  

**Tradeoff:**
- SQL = Strong consistency + relationships, but rigid schema
- NoSQL = Flexibility + horizontal scalability, but eventual consistency

**Our Hybrid Approach:**
```
Core business data → PostgreSQL
Variable schema data → MongoDB
Time-series logs → TimescaleDB
```

---

## 2. Multi-Tenant Architecture

### Decision: Shared Database with Tenant Isolation

**Shared DB (Single Schema, tenant_id column)**
```sql
-- Every table has company_id
SELECT * FROM orders WHERE company_id = 'comp_123';
```

**Pros:**
✅ Cost-effective (one database for all tenants)  
✅ Easy migrations (one schema update)  
✅ Resource pooling and efficiency  

**Cons:**
❌ Risk of data leakage (query must always filter by company_id)  
❌ Noisy neighbor problem  
❌ Hard to customize for large enterprises  

**Alternative: Database per Tenant**
```
company_123_db, company_456_db, ...
```

**Pros:**
✅ Complete data isolation  
✅ Can customize schema per tenant  
✅ Easy to move large customers to dedicated servers  

**Cons:**
❌ Expensive (many databases)  
❌ Complex migrations  
❌ Resource waste (underutilized DBs)  

**Our Choice:**
- **Default:** Shared DB with tenant_id for SMB customers
- **Enterprise:** Dedicated DB for companies > $1M GMV
- **Hybrid:** Best of both worlds

---

## 3. RFQ Broadcasting Strategy

### Decision: Intelligent Matching vs Broadcast to All

**Intelligent Match (Chosen)**
```
RFQ → Analyze specs → Match top 20 suppliers → Broadcast
```

**Pros:**
✅ Higher quality quotes (relevant suppliers)  
✅ Less spam for suppliers  
✅ Better conversion rates  
✅ Supplier satisfaction  

**Cons:**
❌ Complex matching algorithm  
❌ Risk of missing good suppliers  
❌ Requires ML for best results  

**Broadcast to All**
```
RFQ → Send to all suppliers in category
```

**Pros:**
✅ Simple implementation  
✅ No supplier missed  

**Cons:**
❌ Spam problem (irrelevant RFQs)  
❌ Supplier fatigue  
❌ Low response rates  

**Our Hybrid:**
- **Auto-match:** Top 20 suppliers (score >= 70)
- **Manual add:** Buyer can add specific suppliers
- **Supplier opt-in:** Suppliers set RFQ preferences

---

## 4. Payment Terms Implementation

### Decision: Event-Based Approach vs Scheduled Jobs

**Event-Based (Chosen)**
```
Order placed → Calculate due date → Schedule reminder events
Kafka → payment.due.7days, payment.due.1day, payment.overdue
```

**Pros:**
✅ Real-time responsiveness  
✅ Decoupled services  
✅ Easy to add new triggers  

**Cons:**
❌ Complex event management  
❌ Event ordering issues  

**Scheduled Jobs (Cron)**
```
Daily cron → Check all invoices → Send reminders
```

**Pros:**
✅ Simple to implement  
✅ Reliable and predictable  

**Cons:**
❌ Not real-time  
❌ Resource-intensive (scan all invoices)  

**Our Implementation:**
```java
// On order creation
scheduler.schedule(
    new PaymentReminderJob(invoiceId),
    dueDate.minusDays(7)
);
```
Uses **distributed scheduler** (Quartz) with event backup.

---

## 5. Bulk Product Upload

### Decision: Async Processing with Queue

**Synchronous Upload**
```
POST /products/bulk → Process 10K products → Return
Timeout risk, poor UX
```

**Async Processing (Chosen)**
```
1. Upload CSV → S3
2. Return job_id immediately
3. Background worker processes
4. Notify on completion
```

**Pros:**
✅ No timeout issues  
✅ Better user experience  
✅ Can handle millions of products  
✅ Retry failed batches  

**Cons:**
❌ More complex (need job status tracking)  
❌ Error handling complexity  

**Implementation:**
```java
@PostMapping("/products/bulk-upload")
public UploadResponse uploadBulk(MultipartFile file) {
    String jobId = UUID.randomUUID().toString();
    
    // Upload to S3
    s3Client.putObject(bucket, jobId, file);
    
    // Queue background job
    JobMessage msg = new JobMessage(jobId, file.getSize());
    kafkaTemplate.send("product-upload-jobs", msg);
    
    return new UploadResponse(jobId, "processing");
}
```

**Status Check:**
```
GET /jobs/{jobId}
{
  "status": "processing",
  "total": 10000,
  "processed": 3500,
  "errors": 12
}
```

---

## 6. Search: Elasticsearch vs PostgreSQL Full-Text

### Decision: Elasticsearch for Product Search

**Why Elasticsearch?**
✅ **Full-text search:** Typo tolerance, synonyms  
✅ **Faceted search:** Filter by specs (material=steel, diameter=2in)  
✅ **Performance:** Sub-second search on millions of products  
✅ **Relevance ranking:** Boost by supplier rating, price  

**Why NOT PostgreSQL?**
❌ Full-text search is limited  
❌ Complex filters are slow  
❌ No fuzzy matching out of the box  

**Tradeoff:**
- ES = Better search experience but eventual consistency
- PG = Strongly consistent but slower search

**Data Flow:**
```
Product created → PostgreSQL (source of truth)
→ Kafka event → Elasticsearch consumer → Index
```

**Consistency:**
- Write to PG first (strong consistency)
- Update ES async (5-second delay acceptable)

---

## 7. Quote Comparison

### Decision: Client-Side Comparison vs Server-Side Analytics

**Client-Side (Chosen for Basic)**
```javascript
// Fetch all quotes, compare in browser
const quotes = await fetch(`/api/v1/rfqs/${rfqId}/quotes`);
const cheapest = quotes.reduce((min, q) => 
    q.totalAmount < min.totalAmount ? q : min
);
```

**Pros:**
✅ Fast (no server roundtrip)  
✅ Interactive (sort, filter instantly)  
✅ Less server load  

**Server-Side (For Advanced)**
```
POST /api/v1/rfqs/{rfqId}/analyze
→ TCO analysis, supplier risk, delivery time
```

**Pros:**
✅ Complex analysis (Total Cost of Ownership)  
✅ ML-based recommendations  
✅ Historical data integration  

**Our Hybrid:**
- Basic comparison: Client-side
- Advanced analytics: Server-side (on-demand)

---

## 8. Credit Limit Management

### Decision: Real-Time Check vs Batch Reconciliation

**Real-Time (Chosen)**
```java
@Transactional
public Order placeOrder(OrderRequest request) {
    Company buyer = companyRepo.findById(request.getCompanyId());
    
    // Pessimistic lock on company row
    companyRepo.lock(buyer);
    
    if (buyer.getCreditUsed() + request.getTotalAmount() 
        > buyer.getCreditLimit()) {
        throw new InsufficientCreditException();
    }
    
    buyer.setCreditUsed(buyer.getCreditUsed() + request.getTotalAmount());
    companyRepo.save(buyer);
    
    // Create order...
}
```

**Pros:**
✅ Prevent over-limit orders  
✅ Real-time protection  

**Cons:**
❌ DB locking (contention)  
❌ Slower order placement  

**Batch Reconciliation**
```
Allow orders → Nightly job reconciles → Suspend if over limit
```

**Pros:**
✅ Faster order flow  

**Cons:**
❌ Risk of over-extension  

**Our Choice:**
- Real-time check (business requirement)
- Use **optimistic locking** with retry to reduce contention

---

## 9. ERP Integration

### Decision: REST API vs Message Queue

**REST API (Synchronous)**
```
ERP → POST /api/v1/orders → Immediate response
```

**Pros:**
✅ Simple integration  
✅ Immediate feedback  
✅ Easier debugging  

**Cons:**
❌ Tight coupling  
❌ Timeouts on large payloads  
❌ Availability dependency  

**Message Queue (Async)**
```
ERP → Publish to Kafka → Platform consumes
Platform → Publish result → ERP consumes
```

**Pros:**
✅ Decoupled  
✅ Handles large volumes  
✅ Retry on failure  

**Cons:**
❌ Complex setup  
❌ No immediate feedback  
❌ Eventual consistency  

**Our Hybrid:**
- **Small integrations:** REST API (< 100 orders/day)
- **Large integrations:** Kafka (> 1000 orders/day)
- **Both:** Support both patterns

---

## 10. Invoice Storage

### Decision: Database + S3 vs Database Only

**Database + S3 (Chosen)**
```
Invoice metadata → PostgreSQL
Invoice PDF → S3
invoice_pdf_url = "s3://invoices/inv_123.pdf"
```

**Pros:**
✅ Cost-effective (S3 cheaper than DB)  
✅ DB stores only metadata  
✅ S3 = 99.999999999% durability  
✅ Easy to serve PDFs via CDN  

**Cons:**
❌ Two systems to manage  
❌ Consistency between DB and S3  

**Database Only**
```
Invoice PDF as BYTEA in PostgreSQL
```

**Pros:**
✅ Single system  
✅ Transactional consistency  

**Cons:**
❌ Expensive (DB > S3)  
❌ DB bloat (millions of PDFs)  
❌ Slow backups  

**Cost Comparison:**
```
10K invoices/day × 200 KB × 365 days × 7 years = 5 TB

PostgreSQL: $0.20/GB/month × 5000 GB = $1,000/month
S3: $0.023/GB/month × 5000 GB = $115/month

Savings: $885/month = $10,620/year
```

---

## 11. Supplier Matching Algorithm

### Decision: Rule-Based vs ML-Based

**Rule-Based (MVP)**
```java
score = 50;
if (specs match) score += 40;
if (nearby) score += 10;
if (high rating) score += supplier.rating * 2;
```

**Pros:**
✅ Explainable  
✅ No training data needed  
✅ Fast to implement  

**Cons:**
❌ Rigid  
❌ Doesn't learn from history  

**ML-Based (Future)**
```python
# Train on historical RFQ → Quote → Order data
model.predict(rfq_features) → supplier_ranking
```

**Pros:**
✅ Learns from patterns  
✅ Improves over time  
✅ Personalized matching  

**Cons:**
❌ Needs training data  
❌ Black box (less explainable)  
❌ Complex infra (ML pipeline)  

**Our Roadmap:**
- **Phase 1:** Rule-based (launch quickly)
- **Phase 2:** Hybrid (rules + ML boost)
- **Phase 3:** Full ML (after 1 year data)

---

## 12. Multi-Currency Support

### Decision: Store in USD + Conversion Layer

**Store in Transaction Currency**
```sql
amount: 100, currency: 'EUR'
```

**Cons:**
❌ Hard to aggregate across currencies  
❌ Complex reporting  

**Store in USD + Original (Chosen)**
```sql
amount_original: 100, currency_original: 'EUR'
amount_usd: 108, exchange_rate: 1.08
```

**Pros:**
✅ Easy aggregations (all in USD)  
✅ Historical exchange rate preserved  
✅ Simple reporting  

**Cons:**
❌ Duplicated data  
❌ Exchange rate API dependency  

---

## Summary: Key Decisions

| Decision | Choice | Primary Reason |
|----------|--------|----------------|
| **Database** | PostgreSQL + MongoDB hybrid | Transactional + Flexible |
| **Multi-Tenancy** | Shared DB + Dedicated for Enterprise | Cost + Customization |
| **RFQ Broadcast** | Intelligent matching | Quality > Quantity |
| **Payment Terms** | Event-based scheduling | Real-time + Scalable |
| **Bulk Upload** | Async with queue | Scalability |
| **Search** | Elasticsearch | Search quality |
| **Quote Compare** | Hybrid (client + server) | UX + Analytics |
| **Credit Check** | Real-time with optimistic lock | Compliance |
| **ERP Integration** | REST + Kafka hybrid | Flexibility |
| **Invoice Storage** | DB + S3 | Cost efficiency |
| **Supplier Match** | Rule-based → ML (roadmap) | MVP → Scale |
| **Currency** | USD base + original | Reporting |

## B2B-Specific Considerations

**Long Sales Cycles:**
- Data retention: 7 years (vs 1 year for B2C)
- Audit trails for every transaction

**Compliance:**
- Tax calculation: Different by region
- Export controls: Sanctions screening

**Customization:**
- White-labeling for large customers
- Custom approval workflows

**Integration:**
- ERP sync is critical (not optional like B2C)
- API-first design mandatory

## Output Checklist

✔ **Tradeoffs Analyzed:** B2B-specific decisions  
✔ **Decisions Justified:** With cost analysis  
✔ **Alternative Approaches:** Considered and compared  
✔ **Roadmap:** MVP → ML progression
