# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Show implementation-level thinking for B2B E-commerce Platform

## API Design

### REST API Endpoints

#### Company Service API
```
POST   /api/v1/companies/register
POST   /api/v1/companies/{companyId}/verify
GET    /api/v1/companies/{companyId}
PUT    /api/v1/companies/{companyId}
POST   /api/v1/companies/{companyId}/users
GET    /api/v1/companies/{companyId}/users
PUT    /api/v1/companies/{companyId}/users/{userId}/role
DELETE /api/v1/companies/{companyId}/users/{userId}
PUT    /api/v1/companies/{companyId}/credit-limit
```

#### Product Service API
```
GET    /api/v1/products
GET    /api/v1/products/{productId}
POST   /api/v1/products                    // Supplier only
PUT    /api/v1/products/{productId}
POST   /api/v1/products/bulk-upload        // CSV/Excel upload
GET    /api/v1/products/{productId}/specs
PUT    /api/v1/products/{productId}/specs
POST   /api/v1/products/{productId}/documents
```

#### RFQ Service API
```
POST   /api/v1/rfqs
GET    /api/v1/rfqs/{rfqId}
GET    /api/v1/companies/{companyId}/rfqs
POST   /api/v1/rfqs/{rfqId}/broadcast
PUT    /api/v1/rfqs/{rfqId}/close
```

#### Quote Service API
```
POST   /api/v1/quotes
GET    /api/v1/quotes/{quoteId}
GET    /api/v1/rfqs/{rfqId}/quotes
POST   /api/v1/quotes/{quoteId}/negotiate
POST   /api/v1/quotes/{quoteId}/accept
POST   /api/v1/quotes/{quoteId}/reject
```

#### Order Service API
```
POST   /api/v1/orders
GET    /api/v1/orders/{orderId}
GET    /api/v1/companies/{companyId}/orders
PUT    /api/v1/orders/{orderId}/split-shipment
GET    /api/v1/orders/{orderId}/po-document
```

#### Invoice Service API
```
POST   /api/v1/invoices
GET    /api/v1/invoices/{invoiceId}
GET    /api/v1/invoices/{invoiceId}/pdf
PUT    /api/v1/invoices/{invoiceId}/payment-status
POST   /api/v1/invoices/{invoiceId}/credit-note
```

### Sample Request/Response

#### POST /api/v1/rfqs
**Request:**
```json
{
  "companyId": "comp_123",
  "userId": "user_456",
  "title": "Request for 10,000 units of Steel Pipes",
  "description": "Need 10,000 units of stainless steel pipes for construction project",
  "category": "industrial_materials",
  "specifications": {
    "material": "Stainless Steel 304",
    "diameter": "2 inches",
    "length": "10 feet",
    "thickness": "2mm",
    "certification": "ISO 9001"
  },
  "quantity": 10000,
  "unit": "pieces",
  "targetPrice": 25.50,
  "currency": "USD",
  "deliveryLocation": {
    "city": "Houston",
    "state": "TX",
    "country": "USA"
  },
  "deliveryDate": "2026-04-15",
  "paymentTerms": "Net 45",
  "validUntil": "2026-03-15"
}
```

**Response:**
```json
{
  "rfqId": "rfq_789",
  "status": "active",
  "matchedSuppliers": 15,
  "broadcastedTo": [
    {
      "supplierId": "supp_001",
      "supplierName": "Global Steel Inc",
      "matchScore": 95
    },
    {
      "supplierId": "supp_002",
      "supplierName": "Metro Metals",
      "matchScore": 88
    }
  ],
  "createdAt": "2026-02-13T10:30:00Z",
  "expiresAt": "2026-03-15T23:59:59Z"
}
```

#### POST /api/v1/quotes
**Request:**
```json
{
  "rfqId": "rfq_789",
  "supplierId": "supp_001",
  "items": [
    {
      "productId": "prod_123",
      "quantity": 10000,
      "unitPrice": 24.75,
      "currency": "USD",
      "moq": 5000,
      "leadTime": 30
    }
  ],
  "totalAmount": 247500.00,
  "paymentTerms": "Net 45",
  "deliveryTerms": "FOB Houston",
  "validUntil": "2026-03-10",
  "notes": "Price includes delivery to Houston port. Volume discount applied."
}
```

**Response:**
```json
{
  "quoteId": "quote_456",
  "status": "submitted",
  "buyerNotified": true,
  "savings": {
    "amount": 7500.00,
    "percentage": 2.94
  },
  "createdAt": "2026-02-14T14:20:00Z"
}
```

## Database Design

### Company Service Schema

```sql
-- Companies table
CREATE TABLE companies (
    company_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    legal_name VARCHAR(255) NOT NULL,
    trade_name VARCHAR(255),
    registration_number VARCHAR(100),
    tax_id VARCHAR(100),
    company_type VARCHAR(50), -- 'buyer', 'supplier', 'both'
    industry VARCHAR(100),
    website VARCHAR(255),
    verification_status VARCHAR(50), -- 'pending', 'verified', 'rejected'
    credit_limit DECIMAL(15, 2) DEFAULT 0,
    credit_used DECIMAL(15, 2) DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_verification (verification_status),
    INDEX idx_company_type (company_type)
);

-- Users table (multi-user per company)
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID REFERENCES companies(company_id),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    role VARCHAR(50), -- 'admin', 'buyer', 'manager', 'approver'
    phone VARCHAR(20),
    is_active BOOLEAN DEFAULT TRUE,
    last_login TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_company (company_id),
    INDEX idx_email (email),
    INDEX idx_role (role)
);

-- Permissions table for RBAC
CREATE TABLE permissions (
    permission_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role VARCHAR(50),
    resource VARCHAR(100), -- 'rfqs', 'orders', 'quotes'
    action VARCHAR(50), -- 'create', 'read', 'update', 'delete', 'approve'
    UNIQUE (role, resource, action)
);

-- Company addresses
CREATE TABLE company_addresses (
    address_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID REFERENCES companies(company_id),
    address_type VARCHAR(50), -- 'billing', 'shipping', 'warehouse'
    street VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    zip_code VARCHAR(20),
    country VARCHAR(100),
    is_primary BOOLEAN DEFAULT FALSE,
    INDEX idx_company (company_id),
    INDEX idx_type (address_type)
);
```

### Product Service Schema

```sql
-- Products table
CREATE TABLE products (
    product_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    supplier_id UUID REFERENCES companies(company_id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category_id UUID REFERENCES categories(category_id),
    sku VARCHAR(100),
    brand VARCHAR(100),
    base_price DECIMAL(12, 2),
    currency VARCHAR(3) DEFAULT 'USD',
    moq INT, -- Minimum Order Quantity
    unit VARCHAR(50), -- 'pieces', 'kg', 'liters'
    lead_time_days INT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_supplier (supplier_id),
    INDEX idx_category (category_id),
    INDEX idx_sku (sku),
    FULLTEXT idx_search (name, description)
);

-- Product specifications (key-value pairs)
CREATE TABLE product_specs (
    spec_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(product_id),
    spec_name VARCHAR(100), -- 'material', 'diameter', 'certification'
    spec_value VARCHAR(255),
    unit VARCHAR(50),
    INDEX idx_product (product_id),
    INDEX idx_spec_name (spec_name)
);

-- Pricing tiers (volume-based pricing)
CREATE TABLE pricing_tiers (
    tier_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(product_id),
    min_quantity INT,
    max_quantity INT,
    unit_price DECIMAL(12, 2),
    INDEX idx_product (product_id)
);

-- Product documents (datasheets, certifications)
CREATE TABLE product_documents (
    document_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(product_id),
    document_type VARCHAR(50), -- 'datasheet', 'certification', 'safety'
    document_name VARCHAR(255),
    document_url VARCHAR(500),
    upload_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_product (product_id)
);
```

### RFQ Service Schema

```sql
-- RFQs table
CREATE TABLE rfqs (
    rfq_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID REFERENCES companies(company_id),
    user_id UUID REFERENCES users(user_id),
    title VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(100),
    quantity INT,
    unit VARCHAR(50),
    target_price DECIMAL(12, 2),
    currency VARCHAR(3) DEFAULT 'USD',
    delivery_location JSON,
    delivery_date DATE,
    payment_terms VARCHAR(50), -- 'Net 30', 'Net 60'
    status VARCHAR(50), -- 'draft', 'active', 'closed', 'expired'
    valid_until TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_company (company_id),
    INDEX idx_status (status),
    INDEX idx_category (category),
    INDEX idx_valid_until (valid_until)
);

-- RFQ specifications
CREATE TABLE rfq_specs (
    spec_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rfq_id UUID REFERENCES rfqs(rfq_id),
    spec_name VARCHAR(100),
    spec_value VARCHAR(255),
    is_mandatory BOOLEAN DEFAULT TRUE,
    INDEX idx_rfq (rfq_id)
);

-- RFQ broadcasts (which suppliers received this RFQ)
CREATE TABLE rfq_broadcasts (
    broadcast_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rfq_id UUID REFERENCES rfqs(rfq_id),
    supplier_id UUID REFERENCES companies(company_id),
    match_score INT, -- 0-100
    sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    viewed_at TIMESTAMP,
    INDEX idx_rfq (rfq_id),
    INDEX idx_supplier (supplier_id)
);
```

### Quote Service Schema

```sql
-- Quotes table
CREATE TABLE quotes (
    quote_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rfq_id UUID REFERENCES rfqs(rfq_id),
    supplier_id UUID REFERENCES companies(company_id),
    total_amount DECIMAL(15, 2),
    currency VARCHAR(3) DEFAULT 'USD',
    payment_terms VARCHAR(50),
    delivery_terms VARCHAR(100), -- 'FOB', 'CIF', 'DDP'
    lead_time_days INT,
    valid_until TIMESTAMP,
    status VARCHAR(50), -- 'submitted', 'negotiating', 'accepted', 'rejected'
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_rfq (rfq_id),
    INDEX idx_supplier (supplier_id),
    INDEX idx_status (status)
);

-- Quote line items
CREATE TABLE quote_items (
    item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    quote_id UUID REFERENCES quotes(quote_id),
    product_id UUID,
    quantity INT,
    unit_price DECIMAL(12, 2),
    total_price DECIMAL(15, 2),
    moq INT,
    INDEX idx_quote (quote_id)
);

-- Quote negotiations (conversation log)
CREATE TABLE quote_negotiations (
    negotiation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    quote_id UUID REFERENCES quotes(quote_id),
    from_user_id UUID REFERENCES users(user_id),
    message TEXT,
    proposed_price DECIMAL(15, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_quote (quote_id)
);
```

### Order Service Schema

```sql
-- Orders table (Sharded by company_id)
CREATE TABLE orders (
    order_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    po_number VARCHAR(100) UNIQUE, -- Purchase Order number
    buyer_company_id UUID NOT NULL,
    supplier_company_id UUID NOT NULL,
    quote_id UUID REFERENCES quotes(quote_id),
    total_amount DECIMAL(15, 2),
    currency VARCHAR(3) DEFAULT 'USD',
    payment_terms VARCHAR(50),
    payment_status VARCHAR(50), -- 'pending', 'partial', 'paid'
    order_status VARCHAR(50), -- 'confirmed', 'in_production', 'shipped', 'delivered'
    shipping_address JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_buyer (buyer_company_id),
    INDEX idx_supplier (supplier_company_id),
    INDEX idx_status (order_status),
    INDEX idx_po (po_number)
);

-- Order line items
CREATE TABLE order_items (
    item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID REFERENCES orders(order_id),
    product_id UUID,
    quantity INT,
    unit_price DECIMAL(12, 2),
    total_price DECIMAL(15, 2),
    INDEX idx_order (order_id)
);

-- Shipments (for split shipments)
CREATE TABLE shipments (
    shipment_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID REFERENCES orders(order_id),
    tracking_number VARCHAR(100),
    carrier VARCHAR(100),
    shipped_date DATE,
    estimated_delivery DATE,
    actual_delivery DATE,
    status VARCHAR(50), -- 'pending', 'in_transit', 'delivered'
    INDEX idx_order (order_id),
    INDEX idx_tracking (tracking_number)
);
```

### Invoice Service Schema

```sql
-- Invoices table
CREATE TABLE invoices (
    invoice_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_number VARCHAR(100) UNIQUE,
    order_id UUID REFERENCES orders(order_id),
    buyer_company_id UUID,
    supplier_company_id UUID,
    amount DECIMAL(15, 2),
    tax_amount DECIMAL(15, 2),
    total_amount DECIMAL(15, 2),
    currency VARCHAR(3) DEFAULT 'USD',
    payment_terms VARCHAR(50),
    due_date DATE,
    payment_status VARCHAR(50), -- 'pending', 'overdue', 'paid'
    payment_date DATE,
    invoice_pdf_url VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_order (order_id),
    INDEX idx_buyer (buyer_company_id),
    INDEX idx_supplier (supplier_company_id),
    INDEX idx_payment_status (payment_status),
    INDEX idx_due_date (due_date)
);
```

### Indexing Strategy
- **Primary Keys:** UUID for distributed systems
- **Foreign Keys:** Indexed for JOINs
- **Search Fields:** Full-text index on product name/description
- **Filter Fields:** Index on status, company_id, dates
- **Composite Indices:** (company_id, status) for dashboards

### Partitioning Strategy
- **RFQs:** Partition by created_at (monthly)
- **Orders:** Shard by buyer_company_id (hash-based)
- **Products:** Shard by category or supplier region
- **Invoices:** Partition by created_at (monthly), shard by company

## Code-Level Design

### RFQ Service - Create and Broadcast RFQ (Java Spring Boot)

```java
@Service
public class RFQService {
    
    @Autowired
    private RFQRepository rfqRepository;
    
    @Autowired
    private SupplierMatchingService matchingService;
    
    @Autowired
    private KafkaTemplate<String, RFQEvent> kafkaTemplate;
    
    @Autowired
    private NotificationService notificationService;
    
    @Transactional
    public RFQResponse createAndBroadcastRFQ(RFQRequest request) {
        // Step 1: Validate request
        validateRFQRequest(request);
        
        // Step 2: Create RFQ entity
        RFQ rfq = new RFQ();
        rfq.setRfqId(UUID.randomUUID().toString());
        rfq.setCompanyId(request.getCompanyId());
        rfq.setTitle(request.getTitle());
        rfq.setSpecifications(request.getSpecifications());
        rfq.setQuantity(request.getQuantity());
        rfq.setTargetPrice(request.getTargetPrice());
        rfq.setStatus("active");
        rfq.setValidUntil(request.getValidUntil());
        
        // Step 3: Save to database
        rfqRepository.save(rfq);
        
        // Step 4: Match with suppliers
        List<SupplierMatch> matches = matchingService.findMatchingSuppliers(
            request.getCategory(),
            request.getSpecifications(),
            request.getDeliveryLocation()
        );
        
        // Step 5: Broadcast to top suppliers
        int broadcastCount = 0;
        for (SupplierMatch match : matches) {
            if (match.getMatchScore() >= 70 && broadcastCount < 20) {
                broadcastToSupplier(rfq, match.getSupplierId());
                broadcastCount++;
            }
        }
        
        // Step 6: Publish event to Kafka
        RFQEvent event = new RFQEvent("rfq.created", rfq);
        kafkaTemplate.send("rfq-events", event);
        
        // Step 7: Notify buyer
        notificationService.sendRFQCreatedNotification(
            request.getUserId(),
            rfq.getRfqId(),
            broadcastCount
        );
        
        // Step 8: Return response
        return RFQResponse.builder()
            .rfqId(rfq.getRfqId())
            .status(rfq.getStatus())
            .matchedSuppliers(matches.size())
            .broadcastedTo(broadcastCount)
            .build();
    }
    
    private void broadcastToSupplier(RFQ rfq, String supplierId) {
        RFQBroadcast broadcast = new RFQBroadcast();
        broadcast.setRfqId(rfq.getRfqId());
        broadcast.setSupplierId(supplierId);
        broadcast.setSentAt(Instant.now());
        
        rfqBroadcastRepository.save(broadcast);
        
        // Send notification to supplier
        notificationService.sendRFQNotificationToSupplier(
            supplierId,
            rfq
        );
    }
}
```

### Supplier Matching Algorithm

```java
@Service
public class SupplierMatchingService {
    
    public List<SupplierMatch> findMatchingSuppliers(
        String category,
        Map<String, String> requiredSpecs,
        Location deliveryLocation
    ) {
        List<SupplierMatch> matches = new ArrayList<>();
        
        // Query suppliers in category
        List<Supplier> suppliers = supplierRepository
            .findByCategory(category)
            .stream()
            .filter(s -> s.isVerified() && s.isActive())
            .collect(Collectors.toList());
        
        for (Supplier supplier : suppliers) {
            int score = calculateMatchScore(
                supplier,
                requiredSpecs,
                deliveryLocation
            );
            
            if (score > 0) {
                matches.add(new SupplierMatch(
                    supplier.getSupplierId(),
                    supplier.getName(),
                    score
                ));
            }
        }
        
        // Sort by score (descending)
        matches.sort((a, b) -> b.getMatchScore() - a.getMatchScore());
        
        return matches;
    }
    
    private int calculateMatchScore(
        Supplier supplier,
        Map<String, String> requiredSpecs,
        Location deliveryLocation
    ) {
        int score = 50; // Base score
        
        // Match specifications (40 points)
        int specMatches = 0;
        int totalSpecs = requiredSpecs.size();
        
        for (Map.Entry<String, String> entry : requiredSpecs.entrySet()) {
            if (supplier.hasSpec(entry.getKey(), entry.getValue())) {
                specMatches++;
            }
        }
        
        score += (specMatches * 40) / totalSpecs;
        
        // Proximity bonus (10 points)
        double distance = calculateDistance(
            supplier.getLocation(),
            deliveryLocation
        );
        
        if (distance < 100) score += 10;
        else if (distance < 500) score += 5;
        
        // Supplier rating bonus (10 points)
        score += (int) (supplier.getRating() * 2); // Rating 0-5 → 0-10 points
        
        return Math.min(score, 100);
    }
}
```

## Design Patterns Used

### 1. Strategy Pattern (Payment Terms)
```java
interface PaymentTermsStrategy {
    PaymentSchedule calculatePaymentSchedule(Order order);
}

class Net30Strategy implements PaymentTermsStrategy {
    public PaymentSchedule calculatePaymentSchedule(Order order) {
        return new PaymentSchedule(
            order.getTotalAmount(),
            order.getCreatedAt().plusDays(30)
        );
    }
}

class Net60Strategy implements PaymentTermsStrategy {
    // Similar implementation
}
```

### 2. Saga Pattern (Distributed Transactions)
For Order → Inventory → Invoice flow

### 3. Factory Pattern (Document Generation)
```java
interface DocumentGenerator {
    byte[] generate(Object data);
}

class InvoicePDFGenerator implements DocumentGenerator { }
class PODocumentGenerator implements DocumentGenerator { }
```

### 4. Observer Pattern (Event-Driven)
Kafka events trigger multiple services

## Technology Choices

### Backend Framework
- **Java Spring Boot:** Enterprise-grade, mature ecosystem
- **Python FastAPI:** For ML-based supplier matching

### API Documentation
- **Swagger/OpenAPI:** Auto-generated API docs

### Bulk Processing
- **Apache Spark:** For large CSV uploads, report generation

### Workflow Engine
- **Camunda:** For complex approval workflows

## Output Checklist

✔ **Detailed API Specification:** B2B-specific endpoints  
✔ **Database Schema:** Multi-tenant, RBAC, compliance  
✔ **Code Examples:** RFQ creation, supplier matching  
✔ **Design Patterns:** Saga, Strategy, Observer  
✔ **Developer-Ready Design:** Production-grade implementation
