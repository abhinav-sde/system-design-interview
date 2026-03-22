# Step 4 → High Level Design (HLD)

## Goal
Show system architecture for B2B E-commerce Platform

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CLIENTS & INTEGRATIONS                          │
│   Web Portal   Admin Portal   Mobile   ERP Systems   API Clients        │
└──────────────────────────────┬──────────────────────────────────────────┘
                               │
                      ┌────────▼────────┐
                      │   CDN + WAF      │
                      │  (CloudFlare)    │
                      └────────┬─────────┘
                               │
                      ┌────────▼────────┐
                      │  Load Balancer   │
                      │   (Layer 7)      │
                      │  SSL Termination │
                      └────────┬─────────┘
                               │
                      ┌────────▼────────┐
                      │  API Gateway     │
                      │ (Kong/Apigee)    │
                      │ Auth, Rate Limit │
                      │ API Versioning   │
                      └────────┬─────────┘
                               │
      ┌────────────────────────┼────────────────────────┐
      │                        │                        │
┌─────▼─────┐          ┌───────▼───────┐      ┌───────▼───────┐
│ Company   │          │   Product     │      │     RFQ       │
│ Service   │          │   Service     │      │   Service     │
│           │          │               │      │               │
│• Profile  │          │• Catalog Mgmt │      │• Create RFQ   │
│• Users    │          │• Bulk Upload  │      │• Broadcast    │
│• RBAC     │          │• Specs        │      │• Quote Match  │
│• KYC      │          │               │      │               │
└─────┬─────┘          └───────┬───────┘      └───────┬───────┘
      │                        │                        │
      │                ┌───────▼───────┐                │
      │                │  Search       │                │
      │                │  Service      │                │
      │                │(Elasticsearch)│                │
      │                │• Faceted      │                │
      │                │• Specs Match  │                │
      │                └───────────────┘                │
      │                                                 │
┌─────▼─────┐          ┌───────▼───────┐      ┌───────▼───────┐
│  Quote    │          │  Inventory    │      │    Order      │
│ Service   │          │   Service     │      │   Service     │
│           │          │               │      │               │
│• Generate │          │• Multi-Whouse │      │• PO Generate  │
│• Compare  │          │• Stock Track  │      │• Split Ship   │
│• Negotiate│          │• Reserve      │      │• Fulfillment  │
└─────┬─────┘          └───────┬───────┘      └───────┬───────┘
      │                        │                        │
┌─────▼─────┐          ┌───────▼───────┐      ┌───────▼───────┐
│ Payment   │          │   Invoice     │      │  Shipping     │
│  Terms    │          │   Service     │      │   Service     │
│  Service  │          │               │      │               │
│           │          │• Generate     │      │• Freight Fwd  │
│• Net 30/60│          │• Track        │      │• Multi-drop   │
│• Credit   │          │• Statements   │      │• Customs      │
└─────┬─────┘          └───────────────┘      └───────────────┘
      │                                                 │
      └──────────────────────┬──────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   Redis Cache   │
                    │• Product Cache  │
                    │• Company Cache  │
                    │• Session Cache  │
                    │• RFQ Cache      │
                    └────────┬────────┘
                             │
      ┌──────────────────────┼──────────────────────────┐
      │                      │                          │
┌─────▼─────┐        ┌───────▼───────┐        ┌────────▼────────┐
│ Company   │        │   Product     │        │  Transaction    │
│    DB     │        │      DB       │        │      DB         │
│(PostgreSQL│        │ (PostgreSQL)  │        │  (PostgreSQL)   │
│Master-Mstr│        │   Sharded     │        │    Sharded      │
└───────────┘        └───────┬───────┘        └────────┬────────┘
                             │                          │
                    ┌────────▼──────────────────────────▼────────┐
                    │          Message Queue (Kafka)             │
                    │  Topics: rfq.created, quote.submitted,     │
                    │  order.placed, invoice.generated           │
                    └────────┬───────────────────────────────────┘
                             │
      ┌──────────────────────┼──────────────────────┐
      │                      │                      │
┌─────▼─────┐        ┌───────▼───────┐    ┌────────▼────────┐
│Notification│       │   Analytics   │    │  Integration    │
│  Service  │        │   Service     │    │    Service      │
│           │        │               │    │                 │
│• Email    │        │• BI Reports   │    │• ERP Connector  │
│• SMS      │        │• Dashboards   │    │• API Gateway    │
│• Alerts   │        │               │    │• Webhooks       │
└───────────┘        └───────┬───────┘    └────────┬────────┘
                             │                      │
                    ┌────────▼────────┐    ┌────────▼────────┐
                    │  Data Warehouse │    │  External APIs  │
                    │   (Snowflake)   │    │                 │
                    │• Historical     │    │• Payment Gateways│
                    │• Aggregates     │    │• Shipping APIs  │
                    │• ML for Match   │    │• Tax Calculators│
                    └─────────────────┘    └─────────────────┘
```

## Component Breakdown

### 1. Client Layer

#### Web Portal (Desktop-First)
- **Buyer Portal:** Search products, create RFQs, place orders, track shipments
- **Supplier Portal:** Manage catalog, respond to RFQs, view orders
- **Technology:** React + TypeScript, Material-UI

#### Admin Portal
- **Internal Operations:** Approve suppliers, monitor transactions, resolve disputes
- **Technology:** React Admin framework

#### ERP Integration
- **SAP, Oracle, Microsoft Dynamics connectors**
- **Bidirectional sync:** Orders, inventory, invoices
- **Protocol:** REST API, SOAP (legacy), EDI

### 2. API Gateway (Kong/Apigee)
- **Authentication:** JWT tokens, API keys, OAuth 2.0
- **Rate Limiting:** Per company quotas
- **API Versioning:** /v1, /v2 with 1-year deprecation cycle
- **Request Routing:** Route to appropriate microservice
- **Security:** Input validation, SQL injection prevention
- **Monitoring:** Request logs, latency tracking

### 3. Microservices

#### Company Service
**Responsibilities:**
- Company registration and profile management
- User management (multi-user accounts)
- Role-based access control (Admin, Buyer, Manager, Approver)
- KYC verification workflow
- Credit limit management

**Key APIs:**
- `POST /api/v1/companies/register`
- `GET /api/v1/companies/{companyId}`
- `POST /api/v1/companies/{companyId}/users`
- `PUT /api/v1/companies/{companyId}/credit-limit`

#### Product Service
**Responsibilities:**
- Product catalog CRUD
- Bulk product upload (CSV, Excel, API)
- Product categorization (industry taxonomy)
- Specifications and certifications management
- Image and document management

**Key APIs:**
- `POST /api/v1/products`
- `GET /api/v1/products/{productId}`
- `POST /api/v1/products/bulk-upload`
- `PUT /api/v1/products/{productId}/specs`

#### Search Service (Elasticsearch)
**Responsibilities:**
- Full-text search across products
- Faceted search (category, specs, certifications, location)
- Fuzzy matching for product names
- Supplier search and filtering

**Key Features:**
- Complex boolean queries
- Geo-proximity search for local suppliers
- Search result ranking based on supplier ratings
- Autocomplete and suggestions

#### RFQ Service
**Responsibilities:**
- RFQ creation and validation
- RFQ broadcasting to relevant suppliers
- RFQ tracking and status management
- Supplier matching algorithm

**Workflow:**
1. Buyer creates RFQ with specifications
2. System matches with qualified suppliers
3. Broadcast to selected suppliers
4. Track responses and quotes

**Key APIs:**
- `POST /api/v1/rfqs`
- `GET /api/v1/rfqs/{rfqId}`
- `POST /api/v1/rfqs/{rfqId}/broadcast`

#### Quote Service
**Responsibilities:**
- Quote generation by suppliers
- Quote comparison tools
- Negotiation workflow
- Quote acceptance and PO generation

**Key APIs:**
- `POST /api/v1/quotes`
- `GET /api/v1/rfqs/{rfqId}/quotes`
- `POST /api/v1/quotes/{quoteId}/negotiate`
- `POST /api/v1/quotes/{quoteId}/accept`

#### Order Service
**Responsibilities:**
- Order placement from accepted quotes
- PO generation and tracking
- Multi-line item orders
- Split shipment management
- Order status tracking

**Key APIs:**
- `POST /api/v1/orders`
- `GET /api/v1/orders/{orderId}`
- `PUT /api/v1/orders/{orderId}/split-shipment`

#### Inventory Service
**Responsibilities:**
- Multi-warehouse inventory tracking
- Stock reservation for quotes
- Low stock alerts
- Inventory sync with supplier ERPs

**Key Features:**
- Real-time stock updates
- Warehouse management
- Allocation rules (nearest warehouse)

#### Payment Terms Service
**Responsibilities:**
- Net payment terms (Net 30, 60, 90)
- Credit line management
- Payment tracking
- Payment reminders

**Key APIs:**
- `GET /api/v1/companies/{companyId}/credit-status`
- `POST /api/v1/orders/{orderId}/payment-schedule`

#### Invoice Service
**Responsibilities:**
- Invoice generation from orders
- Invoice tracking and status
- Credit/debit note issuance
- Invoice PDF generation

**Key APIs:**
- `POST /api/v1/invoices`
- `GET /api/v1/invoices/{invoiceId}`
- `GET /api/v1/invoices/{invoiceId}/pdf`

#### Shipping Service
**Responsibilities:**
- Integration with freight forwarders (DHL, FedEx)
- Multi-drop shipments
- Customs documentation
- Shipment tracking

### 4. Caching Layer (Redis Cluster)
**Cached Data:**
- **Product catalog:** Hot products, frequently searched items
- **Company profiles:** Active companies
- **RFQs:** Active RFQs and recent quotes
- **Session data:** User sessions with RBAC context
- **Search results:** Popular searches

**Cache Strategy:**
- **Write-through** for company data
- **Lazy loading** for product catalog
- **TTL:** 10 minutes for catalog, 1 hour for company data

### 5. Databases

#### Company DB (PostgreSQL Master-Master)
- **Data:** Companies, users, roles, permissions
- **Replication:** Active-active for high availability
- **Backup:** Continuous + daily snapshots

#### Product DB (PostgreSQL Sharded)
- **Sharding Strategy:** By category or supplier region
- **Data:** Products, specs, images URLs, documents
- **Indices:** Full-text on name/description, specs

#### Transaction DB (PostgreSQL Sharded)
- **Sharding Strategy:** By company_id
- **Data:** RFQs, quotes, orders, invoices
- **Compliance:** 7-year retention

### 6. Message Queue (Kafka)

**Topics:**
- `rfq.created` → Trigger supplier notifications
- `quote.submitted` → Update RFQ dashboard
- `order.placed` → Inventory reservation, invoice generation
- `invoice.generated` → Send to buyer, update accounting
- `payment.received` → Update payment status, release goods

**Benefits:**
- Decouples services
- Event sourcing for audit trail
- Async processing for bulk operations

### 7. Supporting Services

#### Notification Service
- **Email:** Transactional (order confirmed, invoice sent)
- **SMS:** Payment reminders, urgent alerts
- **In-App:** RFQ status updates
- **Technology:** SendGrid, Twilio

#### Analytics Service
- **Real-time metrics:** Active RFQs, quote response rate
- **Dashboards:** GMV, conversion funnel, supplier performance
- **ML Models:** Supplier-buyer matching, demand forecasting

#### Integration Service
- **ERP Connectors:** Bidirectional sync with SAP, Oracle
- **REST API:** For third-party integrations
- **Webhooks:** Event notifications to external systems
- **EDI Gateway:** Support for B2B EDI standards

### 8. Data Warehouse (Snowflake)
**Purpose:**
- Historical analysis
- Business intelligence
- Regulatory reporting
- ML training data

**ETL Pipeline:**
- Real-time streaming from Kafka
- Batch loads for historical data
- Transformation for analytics

## Data Flow Examples

### Flow 1: RFQ to Order
```
1. Buyer creates RFQ → RFQ Service
2. RFQ Service → Kafka (rfq.created event)
3. Quote Service consumes event → Notify matched suppliers
4. Suppliers submit quotes → Quote Service
5. Buyer compares quotes → Select best quote
6. Accept quote → Order Service (generate PO)
7. Order Service → Inventory Service (reserve stock)
8. Order confirmed → Kafka (order.placed event)
9. Invoice Service generates invoice
10. Notification Service → Email buyer + supplier
```

### Flow 2: Bulk Product Upload
```
1. Supplier uploads CSV → Product Service
2. Product Service validates → Queue background job
3. Background worker processes → Batch insert to Product DB
4. Update Search Service (Elasticsearch)
5. Notify supplier of completion
```

### Flow 3: ERP Integration
```
1. External ERP → POST /api/v1/orders (new order)
2. API Gateway → Authenticate, rate limit
3. Order Service → Create order
4. Inventory Service → Reserve stock
5. Response → Order ID, status
6. Webhook → Notify ERP of status updates
```

## Distributed System Strategies

### High Availability
- Multi-AZ deployment across 3 availability zones
- Master-master DB replication for writes
- Auto-scaling for API servers (based on CPU, queue depth)
- Health checks every 30 seconds

### Data Consistency
- **Strong consistency:** Orders, payments, inventory (ACID)
- **Eventual consistency:** Product catalog, RFQ feed (within 5 min)
- **Distributed transactions:** Saga pattern for order + inventory + invoice

### Fault Tolerance
- Circuit breakers for external APIs (ERP, shipping)
- Retry with exponential backoff (max 3 retries)
- Dead letter queues for failed messages
- Graceful degradation (show stale catalog if DB down)

### Security
- WAF (Web Application Firewall) for DDoS protection
- Encryption at rest (AES-256) and in transit (TLS 1.3)
- API key rotation every 90 days
- Audit logs for all financial transactions

## Technology Stack Summary

| Layer | Technology |
|-------|------------|
| **Frontend** | React, TypeScript, Material-UI |
| **API Gateway** | Kong, Apigee |
| **Services** | Java Spring Boot, Python FastAPI |
| **Cache** | Redis Cluster (5 nodes) |
| **Database** | PostgreSQL (sharded) |
| **Search** | Elasticsearch |
| **Queue** | Apache Kafka |
| **CDN** | CloudFlare |
| **Storage** | AWS S3 (documents, images) |
| **Data Warehouse** | Snowflake |
| **Monitoring** | Datadog, Prometheus, Grafana |
| **ERP Integration** | MuleSoft, Dell Boomi |

## Output Checklist

✔ **Architecture Diagram:** B2B-specific components  
✔ **Component Interaction:** RFQ, quote, order flows  
✔ **Data Flow:** Documented with integrations  
✔ **Technology Choices:** Enterprise-grade stack  
✔ **Multi-Tenancy:** Company isolation strategy
