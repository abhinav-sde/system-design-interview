# Internet-Scale Product System Design

## 📚 Overview

This repository contains comprehensive system design documentation for **12 categories** of internet-scale products, organized with **36 subfolders** covering different product types. Each subfolder contains **6 step-based files** following the industry-standard system design interview approach.

---

## 🗂️ Folder Structure

### **01-Ecommerce**
- **B2C-Retail** (Amazon, Flipkart) ✅ Complete
- **B2B-Platform** (Alibaba, IndiaMART)
- **C2C-Marketplace** (eBay, OLX)

### **02-Social-Media**
- **Feed-Based-Platform** (Facebook, Instagram)
- **Messaging-App** (WhatsApp, Telegram)
- **Video-Content-Platform** (TikTok, Reels)

### **03-Search-Engines**
- **Web-Search** (Google, Bing)
- **Ecommerce-Search** (Product Search)
- **Enterprise-Search** (Document Search)

### **04-Streaming-Services**
- **Video-Streaming** (Netflix, YouTube)
- **Music-Streaming** (Spotify, Apple Music)
- **Live-Streaming** (Twitch, YouTube Live)

### **05-On-Demand-Services**
- **Ride-Sharing** (Uber, Lyft)
- **Food-Delivery** (DoorDash, Swiggy)
- **Package-Delivery** (FedEx, Amazon Logistics)

### **06-Cloud-Storage**
- **File-Storage-Sync** (Dropbox, Google Drive)
- **Photo-Video-Storage** (Google Photos, iCloud)
- **Collaborative-Documents** (Google Docs, Notion)

### **07-Communication-Platforms**
- **Real-Time-Messaging** (Slack, Discord)
- **Video-Conferencing** (Zoom, Google Meet)
- **Email-Service** (Gmail, Outlook)

### **08-Content-Platforms**
- **User-Generated-Video** (YouTube)
- **News-Aggregator** (Reddit, Medium)
- **Blogging-Platform** (WordPress, Blogger)

### **09-Financial-Services**
- **Payment-Gateway** (Stripe, PayPal)
- **Digital-Wallet** (Paytm, Google Pay)
- **Trading-Platform** (Robinhood, Zerodha)

### **10-Gaming-Platforms**
- **Multiplayer-Online-Game** (Fortnite, PUBG)
- **Mobile-Game-Backend** (Clash of Clans)
- **Cloud-Gaming** (Google Stadia, Xbox Cloud)

### **11-Booking-Reservation**
- **Hotel-Booking** (Booking.com, Airbnb)
- **Flight-Booking** (Expedia, MakeMyTrip)
- **Event-Ticketing** (BookMyShow, Ticketmaster)

### **12-Analytics-Monitoring**
- **Web-Analytics** (Google Analytics)
- **APM-Observability** (DataDog, New Relic)
- **Business-Intelligence** (Tableau, PowerBI)

---

## 📋 6-Step System Design Framework

Each subfolder contains these 6 files following the industry-standard approach:

### **Step 1: Functional Requirements** 📝
**File:** `01-functional-requirements.md`

- Clarify use cases
- Define core vs optional features
- Establish scope boundaries
- Document user workflows

**Goal:** Understand what to build

---

### **Step 2: Non-Functional Requirements** ⚙️
**File:** `02-non-functional-requirements.md`

- Performance (Latency, Throughput)
- Scalability (Growth projections)
- Availability (Uptime targets)
- Consistency (Strong vs Eventual)
- Security (Auth, Encryption)
- Reliability (Fault tolerance)

**Goal:** Define quality expectations

---

### **Step 3: Scale Estimation** 📊
**File:** `03-scale-estimation.md`

- User traffic calculations
- Storage requirements
- Bandwidth estimation
- Database sizing
- Cache requirements
- Server estimation

**Goal:** Convert NFRs into concrete numbers

**Example:**
```
10M DAU × 50 requests/day = 500M requests/day
≈ 5,800 requests/sec (normal)
≈ 58,000 requests/sec (peak 10x)
```

---

### **Step 4: High-Level Design (HLD)** 🏗️
**File:** `04-high-level-design.md`

- Architecture diagram
- Component breakdown
- Data flow
- Technology stack
- Distributed system strategies

**Components typically include:**
- Load Balancer
- API Gateway
- Microservices
- Databases
- Cache (Redis)
- Message Queue (Kafka)
- CDN
- Monitoring

**Goal:** Show system architecture

---

### **Step 5: Low-Level Design (LLD)** 🔧
**File:** `05-low-level-design.md`

- API endpoint specifications
- Database schemas
- Code-level examples
- Design patterns
- Error handling
- Technology choices

**Goal:** Implementation-ready design

---

### **Step 6: Tradeoffs** ⚖️
**File:** `06-tradeoffs.md`

Key decisions with analysis:
- SQL vs NoSQL
- Strong vs Eventual Consistency
- Cache strategies
- Monolith vs Microservices
- Sync vs Async communication
- Read replicas vs Sharding
- CDN vs Origin server
- Pessimistic vs Optimistic locking
- Vertical vs Horizontal scaling

**Goal:** Demonstrate senior-level thinking

---

## 🎯 How to Use This Repository

### For Interview Preparation:
1. **Start with one category** (e.g., Ecommerce)
2. **Read all 6 steps** for one subfolder
3. **Practice on whiteboard** - draw diagrams from memory
4. **Compare your approach** with the documented solution
5. **Identify gaps** and study those areas

### For Learning System Design:
1. **Follow the 6-step framework** for any new system
2. **Compare similar systems** (e.g., all streaming services)
3. **Understand tradeoffs** - why one choice over another
4. **Build intuition** for scale estimation

### For Real-World Projects:
1. **Adapt the templates** to your specific needs
2. **Use the database schemas** as starting points
3. **Reference the API designs** for best practices
4. **Apply the tradeoff analysis** to your decisions

---

## ✅ Completion Status

| Category | Subfolders | Status |
|----------|-----------|--------|
| **01-Ecommerce** | 3 | B2C-Retail ✅ Complete, Others: Templates |
| **02-Social-Media** | 3 | Templates created |
| **03-Search-Engines** | 3 | Templates created |
| **04-Streaming-Services** | 3 | Templates created |
| **05-On-Demand-Services** | 3 | Templates created |
| **06-Cloud-Storage** | 3 | Templates created |
| **07-Communication-Platforms** | 3 | Templates created |
| **08-Content-Platforms** | 3 | Templates created |
| **09-Financial-Services** | 3 | Templates created |
| **10-Gaming-Platforms** | 3 | Templates created |
| **11-Booking-Reservation** | 3 | Templates created |
| **12-Analytics-Monitoring** | 3 | Templates created |

**Total:** 36 subfolders × 6 files = **216 files**

---

## 🔥 Featured Complete Example

### 🛒 B2C Ecommerce Platform (Amazon-like)

Located in: [`01-Ecommerce/B2C-Retail/`](file:///d:/Vol-1%20DSA/System%20Design%20Interview/01-Ecommerce/B2C-Retail)

This is a **fully detailed example** with:
- Complete functional requirements
- NFRs with specific metrics
- Detailed scale calculations
- Architecture diagrams
- Database schemas with SQL
- API specifications
- Code examples in Python
- Comprehensive tradeoff analysis

**Use this as a reference template** for filling out other subfolders!

---

## 📖 System Design Interview Steps

```mermaid
graph LR
    A[1. Functional Requirements] --> B[2. Non-Functional Requirements]
    B --> C[3. Scale Estimation]
    C --> D[4. High Level Design]
    D --> E[5. Low Level Design]
    E --> F[6. Discuss Tradeoffs]
```

---

## 🚀 Next Steps

1. **Expand templates** with detailed content for each category
2. **Add architecture diagrams** using tools like draw.io or Mermaid
3. **Include code examples** in multiple languages
4. **Create comparison matrices** across similar systems
5. **Add practice problems** and expected solutions

---

## 🎓 Learning Resources

### Recommended Books:
- *Designing Data-Intensive Applications* by Martin Kleppmann
- *System Design Interview* by Alex Xu (Volumes 1 & 2)

### Online Resources:
- ByteByteGo (YouTube)
- System Design Primer (GitHub)
- High Scalability Blog

### Practice Platforms:
- Pramp
- Interviewing.io
- LeetCode System Design

---

## 📝 Contributing

To expand any subfolder:
1. Use the **B2C-Retail** example as a template
2. Adapt the content to the specific product type
3. Focus on **unique characteristics** of that domain
4. Include **real-world examples** (e.g., how Netflix does it)

---

## 📊 Key Metrics Reference

| System Type | Typical DAU | Peak RPS | Data Size |
|-------------|-------------|----------|-----------|
| **Social Media** | 100M+ | 500K+ | PB scale |
| **Ecommerce** | 10M+ | 100K+ | TB scale |
| **Streaming** | 50M+ | 1M+ | PB scale |
| **Messaging** | 500M+ | 5M+ | PB scale |
| **Search** | 1B+ | 10M+ | PB scale |

---

**Last Updated:** 2026-02-13  
**Total Files:** 216 across 36 subfolders  
**Status:** Templates created, B2C-Retail fully documented
