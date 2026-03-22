# Step 4 → High Level Design (HLD)

## Goal
Show system architecture for B2C E-commerce Platform

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                           CLIENTS                                │
│              Web App    Mobile App    Third-party API            │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   CDN (Static)   │
                    │  CloudFlare/S3   │
                    └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │  Load Balancer   │
                    │   (Layer 7)      │
                    └────────┬─────────┘
                             │
                    ┌────────▼────────┐
                    │  API Gateway     │
                    │ Auth, Rate Limit │
                    └────────┬─────────┘
                             │
      ┌──────────────────────┼──────────────────────┐
      │                      │                      │
┌─────▼─────┐         ┌──────▼──────┐      ┌──────▼──────┐
│  User     │         │  Product    │      │   Order     │
│  Service  │         │  Service    │      │   Service   │
└─────┬─────┘         └──────┬──────┘      └──────┬──────┘
      │                      │                      │
      │              ┌───────▼───────┐              │
      │              │  Search       │              │
      │              │  Service      │              │
      │              │ (Elasticsearch)│             │
      │              └───────────────┘              │
      │                                             │
┌─────▼─────┐         ┌──────▼──────┐      ┌──────▼──────┐
│  Payment  │         │ Inventory   │      │   Cart      │
│  Service  │         │  Service    │      │   Service   │
└─────┬─────┘         └──────┬──────┘      └──────┬──────┘
      │                      │                      │
      └──────────────────────┼──────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   Redis Cache   │
                    │ (Product, User,  │
                    │    Session)      │
                    └─────────────────┘
                             │
      ┌──────────────────────┼──────────────────────┐
      │                      │                      │
┌─────▼─────┐         ┌──────▼──────┐      ┌──────▼──────┐
│  User DB  │         │ Product DB  │      │  Order DB   │
│(PostgreSQL)│        │ (PostgreSQL)│      │(PostgreSQL) │
│Master-Slave│        │   Sharded   │      │  Sharded    │
└───────────┘         └─────────────┘      └─────────────┘
                             │
                    ┌────────▼────────┐
                    │  Message Queue  │
                    │  (Kafka/RabbitMQ)│
                    └────────┬─────────┘
                             │
      ┌──────────────────────┼──────────────────────┐
      │                      │                      │
┌─────▼─────┐         ┌──────▼──────┐      ┌──────▼──────┐
│Notification│        │ Analytics   │      │  Email      │
│  Service  │         │  Service    │      │  Service    │
└───────────┘         └─────────────┘      └─────────────┘
                             │
                    ┌────────▼────────┐
                    │   Data Warehouse│
                    │  (Snowflake)    │
                    └─────────────────┘
```

## Component Breakdown

### 1. Client Layer
- **Web App:** React/Next.js SPA
- **Mobile App:** Native iOS/Android or React Native
- **Admin Panel:** Internal dashboard

### 2. CDN Layer
- **Purpose:** Serve static assets (images, CSS, JS)
- **Technology:** CloudFlare, AWS CloudFront
- **Benefits:** Low latency, reduced load on servers

### 3. Load Balancer
- **Type:** Layer 7 (Application)
- **Technology:** AWS ALB, NGINX
- **Features:** 
  - SSL termination
  - Health checks
  - Auto-scaling integration

### 4. API Gateway
- **Responsibilities:**
  - Authentication/Authorization
  - Rate limiting
  - Request routing
  - API versioning
- **Technology:** Kong, AWS API Gateway, custom NGINX

### 5. Microservices

#### User Service
- User registration/login
- Profile management
- Address management
- Authentication (JWT tokens)

#### Product Service
- CRUD operations for products
- Category management
- Product recommendations
- Image upload/management

#### Search Service
- Full-text search
- Faceted search (filters)
- Auto-suggestions
- Technology: Elasticsearch

#### Cart Service
- Add/remove items
- Update quantities
- Session-based carts
- Persistent carts for logged-in users

#### Order Service
- Order placement
- Order status tracking
- Order history
- Returns/cancellations

#### Inventory Service
- Stock management
- Warehouse coordination
- Low stock alerts
- Prevent overselling

#### Payment Service
- Payment processing (Stripe, PayPal)
- Refund handling
- Transaction logging
- PCI compliance

### 6. Caching Layer (Redis)
- **Product Cache:** Hot products, frequently accessed
- **Session Cache:** User sessions
- **Cart Cache:** Active shopping carts
- **Query Cache:** Common search results

### 7. Databases

#### User DB (PostgreSQL)
- Master-slave replication
- Stores user profiles, addresses, credentials
- Read replicas for scaling

#### Product DB (PostgreSQL)
- Horizontal sharding by category/region
- Stores product catalog
- Read-heavy workload

#### Order DB (PostgreSQL)
- Sharded by user_id or order_date
- Stores order transaction data
- Needs strong consistency

### 8. Message Queue (Kafka/RabbitMQ)
- **Event-driven architecture**
- Events:
  - `order.created`
  - `payment.completed`
  - `inventory.updated`
  - `product.viewed`
- **Benefits:** Async processing, decoupling services

### 9. Supporting Services

#### Notification Service
- Email notifications
- SMS alerts
- Push notifications
- Triggered by queue events

#### Analytics Service
- Real-time analytics
- User behavior tracking
- Product performance metrics

#### Email Service
- Transactional emails (order confirmation)
- Marketing campaigns
- Technology: SendGrid, AWS SES

### 10. Data Warehouse
- **Purpose:** Business intelligence, reporting
- **Technology:** Snowflake, BigQuery
- **Data sources:** All microservices via ETL

## Data Flow Examples

### Flow 1: User Places Order
```
1. User → API Gateway → Order Service
2. Order Service → Inventory Service (check stock)
3. Order Service → Payment Service (process payment)
4. Payment Service → External Gateway (Stripe)
5. Payment Success → Queue (order.created event)
6. Notification Service consumes → Send email
7. Order Service → Order DB (save order)
8. Inventory Service → Update stock
```

### Flow 2: Product Search
```
1. User → API Gateway → Search Service
2. Search Service → Check Redis cache
3. Cache miss → Elasticsearch query
4. Results → Cache in Redis (TTL: 5 min)
5. Return results to user
```

### Flow 3: Add to Cart
```
1. User → API Gateway → Cart Service
2. Cart Service → Redis (session cart)
3. If logged in → Persist to User DB
4. Return updated cart
```

## Distributed System Strategies

### High Availability
- Multi-AZ deployment
- Auto-scaling groups
- Health checks and self-healing
- Circuit breakers for external dependencies

### Data Consistency
- **Strong consistency:** Inventory, payments (ACID transactions)
- **Eventual consistency:** Product catalog, reviews (BASE)
- **2-Phase Commit:** For distributed transactions

### Fault Tolerance
- Retry with exponential backoff
- Dead letter queues for failed events
- Graceful degradation (serve stale cache)

### Monitoring
- Prometheus + Grafana for metrics
- ELK stack for logs
- Jaeger for distributed tracing
- PagerDuty for alerts

## Technology Stack Summary

| Layer | Technology |
|-------|------------|
| **Frontend** | React, Next.js, React Native |
| **API Gateway** | Kong, AWS API Gateway |
| **Services** | Node.js, Go, Java Spring Boot |
| **Cache** | Redis Cluster |
| **Database** | PostgreSQL (sharded) |
| **Search** | Elasticsearch |
| **Queue** | Kafka / RabbitMQ |
| **CDN** | CloudFlare, AWS CloudFront |
| **Storage** | AWS S3 (images/videos) |
| **Monitoring** | Prometheus, Grafana, ELK |

## Output Checklist

✔ **Architecture Diagram:** Complete  
✔ **Component Interaction:** Defined  
✔ **Data Flow:** Documented  
✔ **Technology Choices:** Justified
