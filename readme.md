# System Design Interview Guide

Welcome to the System Design Interview repository. This guide is the standard interview framework, then a catalog of internet-scale product cases. Each case uses the same six documents: requirements, scale, HLD, LLD, and tradeoffs.

## Table of Contents

### 1. Interview Framework
- 1.1 [How do you start a system design interview?](#11-how-do-you-start-a-system-design-interview)
- 1.2 [Functional vs non-functional requirements](#12-functional-vs-non-functional-requirements)
- 1.3 [Why estimate scale?](#13-why-estimate-scale)
- 1.4 [What belongs in high-level design?](#14-what-belongs-in-high-level-design)
- 1.5 [What belongs in low-level design?](#15-what-belongs-in-low-level-design)
- 1.6 [Why discuss tradeoffs?](#16-why-discuss-tradeoffs)

### 2. Building Blocks
- 2.1 [Load balancer, API gateway, CDN](#21-load-balancer-api-gateway-cdn)
- 2.2 [Cache, database, and queue](#22-cache-database-and-queue)
- 2.3 [SQL vs NoSQL](#23-sql-vs-nosql)
- 2.4 [Consistency, availability, and partition tolerance](#24-consistency-availability-and-partition-tolerance)

### 3. Case Catalog
- 3.1 [Ecommerce, social, search](#31-ecommerce-social-search)
- 3.2 [Streaming, on-demand, storage](#32-streaming-on-demand-storage)
- 3.3 [Communication, content, finance](#33-communication-content-finance)
- 3.4 [Gaming, booking, analytics](#34-gaming-booking-analytics)

### 4. Study Tracks in This Repo
- 4.1 [Topic index](#41-topic-index)

---

## 1. Interview Framework

### 1.1 How do you start a system design interview?
- Clarify users, core features, and scope before drawing boxes.
- Agree on MVP vs optional features so the design stays focused.

### 1.2 Functional vs non-functional requirements
- Functional: what the system does.
- Non-functional: latency, throughput, availability, consistency, security, and durability.

### 1.3 Why estimate scale?
- Numbers justify the architecture.
- Estimate DAU, QPS, storage growth, and bandwidth. Peak is often 2x to 10x average.

### 1.4 What belongs in high-level design?
- Clients, gateway, services, data stores, cache, queue, CDN, and monitoring.
- Show the request path and the write path.

### 1.5 What belongs in low-level design?
- APIs, schema, indexes, partitioning, class/module design, and technology choices.

### 1.6 Why discuss tradeoffs?
- Senior interviews score judgment: SQL vs NoSQL, strong vs eventual consistency, cache freshness vs speed, monolith vs microservices.

[Back to Top](#table-of-contents)

---

## 2. Building Blocks

### 2.1 Load balancer, API gateway, CDN
- Load balancer spreads traffic across healthy instances.
- API gateway handles auth, rate limits, and routing.
- CDN caches static and sometimes dynamic content near users.

### 2.2 Cache, database, and queue
- Cache absorbs hot reads. Choose cache-aside, write-through, or write-back.
- Database is the source of truth. Partition when a single node cannot hold the load.
- Queue decouples producers and consumers and smooths spikes.

### 2.3 SQL vs NoSQL
- SQL for relations, transactions, and ad-hoc queries.
- NoSQL for flexible schema, huge write volume, or specialized access patterns.

### 2.4 Consistency, availability, and partition tolerance
- During a partition, choose stronger consistency or higher availability.
- Many user-facing feeds accept eventual consistency. Payments usually need stronger guarantees.

[Back to Top](#table-of-contents)

---

## 3. Case Catalog

### 3.1 Ecommerce, social, search
- Ecommerce: catalog, cart, checkout, inventory, payments.
- Social: feed fan-out, follow graph, media.
- Search: crawl/index/query, ranking, autocomplete.

### 3.2 Streaming, on-demand, storage
- Streaming: upload pipeline, transcoding, CDN playback.
- On-demand: matching, geo index, live location, pricing.
- Storage: chunking, sync, conflict resolution, metadata.

### 3.3 Communication, content, finance
- Chat: websocket/gateway, delivery receipts, fan-out.
- Content: publish, rank, moderate.
- Finance: ledger, idempotency, exactly-once effects, audit.

### 3.4 Gaming, booking, analytics
- Gaming: low-latency state, matchmaking, leaderboards.
- Booking: inventory holds, overbooking rules, consistency.
- Analytics: ingest, stream processing, OLAP queries.

[Back to Top](#table-of-contents)

---

## 4. Study Tracks in This Repo

### 4.1 Topic index
- [System Design Guide](./SYSTEM-DESIGN-GUIDE.md)
- [01 Ecommerce](./01-Ecommerce/)
- [02 Social Media](./02-Social-Media/)
- [03 Search Engines](./03-Search-Engines/)
- [04 Streaming Services](./04-Streaming-Services/)
- [05 On-Demand Services](./05-On-Demand-Services/)
- [06 Cloud Storage](./06-Cloud-Storage/)
- [07 Communication Platforms](./07-Communication-Platforms/)
- [08 Content Platforms](./08-Content-Platforms/)
- [09 Financial Services](./09-Financial-Services/)
- [10 Gaming Platforms](./10-Gaming-Platforms/)
- [11 Booking Reservation](./11-Booking-Reservation/)
- [12 Analytics Monitoring](./12-Analytics-Monitoring/)

Example complete case: [B2C Retail](./01-Ecommerce/B2C-Retail/)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
