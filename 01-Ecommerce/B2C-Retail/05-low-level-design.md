# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Show implementation-level thinking for B2C E-commerce Platform

## API Design

### REST API Endpoints

#### User Service API
```
POST   /api/v1/users/register
POST   /api/v1/users/login
GET    /api/v1/users/{userId}
PUT    /api/v1/users/{userId}
GET    /api/v1/users/{userId}/addresses
POST   /api/v1/users/{userId}/addresses
DELETE /api/v1/users/{userId}/addresses/{addressId}
```

#### Product Service API
```
GET    /api/v1/products
GET    /api/v1/products/{productId}
GET    /api/v1/products/category/{categoryId}
POST   /api/v1/products           // Admin only
PUT    /api/v1/products/{productId}
DELETE /api/v1/products/{productId}
GET    /api/v1/products/{productId}/reviews
POST   /api/v1/products/{productId}/reviews
```

#### Cart Service API
```
GET    /api/v1/cart
POST   /api/v1/cart/items
PUT    /api/v1/cart/items/{itemId}
DELETE /api/v1/cart/items/{itemId}
DELETE /api/v1/cart
```

#### Order Service API
```
POST   /api/v1/orders
GET    /api/v1/orders/{orderId}
GET    /api/v1/users/{userId}/orders
PUT    /api/v1/orders/{orderId}/cancel
POST   /api/v1/orders/{orderId}/return
```

#### Search Service API
```
GET    /api/v1/search?q={query}&category={cat}&price_min={min}&price_max={max}
GET    /api/v1/search/suggestions?q={query}
```

### Sample Request/Response

#### POST /api/v1/orders
**Request:**
```json
{
  "userId": "user123",
  "items": [
    {
      "productId": "prod456",
      "quantity": 2,
      "price": 29.99
    }
  ],
  "shippingAddress": {
    "street": "123 Main St",
    "city": "New York",
    "zipCode": "10001"
  },
  "paymentMethod": {
    "type": "credit_card",
    "token": "tok_visa_1234"
  }
}
```

**Response:**
```json
{
  "orderId": "ord789",
  "status": "processing",
  "totalAmount": 59.98,
  "estimatedDelivery": "2026-02-18",
  "createdAt": "2026-02-13T10:30:00Z"
}
```

## Database Design

### User Service Schema

```sql
-- Users table
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email (email)
);

-- Addresses table
CREATE TABLE addresses (
    address_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    address_type VARCHAR(20), -- 'shipping', 'billing'
    street VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    zip_code VARCHAR(20),
    country VARCHAR(100),
    is_default BOOLEAN DEFAULT FALSE,
    INDEX idx_user_id (user_id)
);
```

### Product Service Schema

```sql
-- Products table
CREATE TABLE products (
    product_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category_id UUID REFERENCES categories(category_id),
    brand VARCHAR(100),
    price DECIMAL(10, 2) NOT NULL,
    discount_percent DECIMAL(5, 2) DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_category (category_id),
    INDEX idx_price (price),
    FULLTEXT idx_name_desc (name, description)
);

-- Product Images table
CREATE TABLE product_images (
    image_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(product_id),
    image_url VARCHAR(500),
    is_primary BOOLEAN DEFAULT FALSE,
    display_order INT,
    INDEX idx_product (product_id)
);

-- Reviews table
CREATE TABLE reviews (
    review_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(product_id),
    user_id UUID REFERENCES users(user_id),
    rating INT CHECK (rating >= 1 AND rating <= 5),
    comment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_product (product_id),
    INDEX idx_user (user_id)
);
```

### Order Service Schema

```sql
-- Orders table (Sharded by user_id)
CREATE TABLE orders (
    order_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    status VARCHAR(50), -- 'pending', 'processing', 'shipped', 'delivered', 'cancelled'
    total_amount DECIMAL(10, 2),
    payment_status VARCHAR(50),
    shipping_address_id UUID,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user (user_id),
    INDEX idx_status (status),
    INDEX idx_created (created_at)
);

-- Order Items table
CREATE TABLE order_items (
    order_item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID REFERENCES orders(order_id),
    product_id UUID,
    quantity INT,
    price DECIMAL(10, 2),
    INDEX idx_order (order_id)
);
```

### Inventory Service Schema

```sql
-- Inventory table
CREATE TABLE inventory (
    inventory_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID UNIQUE NOT NULL,
    warehouse_id UUID,
    available_quantity INT NOT NULL DEFAULT 0,
    reserved_quantity INT NOT NULL DEFAULT 0,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_product (product_id),
    INDEX idx_warehouse (warehouse_id)
);
```

### Indexing Strategy
- **Primary Keys:** UUID for global uniqueness
- **Foreign Keys:** Indexed for JOIN performance
- **Search Fields:** Full-text index on product name/description
- **Filter Fields:** Index on price, category, status
- **Time-based:** Index on created_at for sorting

### Partitioning Strategy
- **Orders:** Partition by `created_at` (monthly partitions)
- **Products:** Shard by `category_id` or geographic region
- **Users:** Shard by `user_id` hash

## Code-Level Design

### Order Service - Place Order (Python/FastAPI)

```python
from fastapi import APIRouter, HTTPException, Depends
from sqlalchemy.orm import Session
import uuid
from datetime import datetime

router = APIRouter()

class OrderService:
    def __init__(self, db: Session):
        self.db = db
        self.inventory_service = InventoryService(db)
        self.payment_service = PaymentService()
        self.notification_service = NotificationService()
    
    async def create_order(self, order_request: OrderRequest) -> Order:
        """
        Create order with inventory reservation and payment processing
        """
        try:
            # Step 1: Validate inventory
            for item in order_request.items:
                if not await self.inventory_service.check_availability(
                    item.product_id, item.quantity
                ):
                    raise HTTPException(
                        status_code=400,
                        detail=f"Product {item.product_id} out of stock"
                    )
            
            # Step 2: Reserve inventory (pessimistic locking)
            reservation_id = await self.inventory_service.reserve_items(
                order_request.items
            )
            
            # Step 3: Process payment
            try:
                payment_result = await self.payment_service.process_payment(
                    order_request.payment_method,
                    order_request.total_amount
                )
            except PaymentException as e:
                # Rollback inventory reservation
                await self.inventory_service.release_reservation(reservation_id)
                raise HTTPException(status_code=402, detail="Payment failed")
            
            # Step 4: Create order record
            order = Order(
                order_id=str(uuid.uuid4()),
                user_id=order_request.user_id,
                status="processing",
                total_amount=order_request.total_amount,
                payment_status="completed",
                created_at=datetime.utcnow()
            )
            self.db.add(order)
            
            # Step 5: Add order items
            for item in order_request.items:
                order_item = OrderItem(
                    order_id=order.order_id,
                    product_id=item.product_id,
                    quantity=item.quantity,
                    price=item.price
                )
                self.db.add(order_item)
            
            # Step 6: Commit transaction
            self.db.commit()
            
            # Step 7: Publish order created event (async)
            await self.publish_event("order.created", order.to_dict())
            
            # Step 8: Send notification (async, non-blocking)
            await self.notification_service.send_order_confirmation(
                order.user_id, order.order_id
            )
            
            return order
            
        except Exception as e:
            self.db.rollback()
            raise HTTPException(status_code=500, detail=str(e))

    async def publish_event(self, event_type: str, data: dict):
        """Publish event to Kafka"""
        await kafka_producer.send(
            topic="orders",
            value={"type": event_type, "data": data}
        )
```

### Inventory Service - Stock Management

```python
class InventoryService:
    async def reserve_items(self, items: List[CartItem]) -> str:
        """
        Reserve inventory with pessimistic locking
        """
        reservation_id = str(uuid.uuid4())
        
        for item in items:
            # Use SELECT FOR UPDATE for pessimistic locking
            inventory = self.db.query(Inventory).filter(
                Inventory.product_id == item.product_id
            ).with_for_update().first()
            
            if inventory.available_quantity < item.quantity:
                raise InsufficientStockException()
            
            # Update quantities
            inventory.available_quantity -= item.quantity
            inventory.reserved_quantity += item.quantity
            
            # Log reservation
            reservation = InventoryReservation(
                reservation_id=reservation_id,
                product_id=item.product_id,
                quantity=item.quantity,
                expires_at=datetime.utcnow() + timedelta(minutes=10)
            )
            self.db.add(reservation)
        
        self.db.commit()
        return reservation_id
```

## Design Patterns Used

### 1. Repository Pattern
- Abstracts data access logic
- Makes testing easier

### 2. Circuit Breaker
```python
from pybreaker import CircuitBreaker

payment_breaker = CircuitBreaker(
    fail_max=5,
    timeout_duration=60
)

@payment_breaker
async def process_payment(amount):
    # Call external payment gateway
    pass
```

### 3. Saga Pattern
For distributed transactions (order + payment + inventory)
- **Orchestration-based:** Order service coordinates
- **Compensation:** Rollback on failure

### 4. CQRS (Command Query Responsibility Segregation)
- Separate read/write models for Product Service
- Write to PostgreSQL, read from Elasticsearch

## Error Handling

### Error Response Format
```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Product ABC is out of stock",
    "details": {
      "productId": "ABC",
      "requested": 5,
      "available": 2
    },
    "timestamp": "2026-02-13T10:30:00Z",
    "requestId": "req-123"
  }
}
```

### Retry Strategy
```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10)
)
async def call_external_service():
    # External API call
    pass
```

## Technology Choices

### Backend Framework
- **Python:** FastAPI (async, high performance)
- **Node.js:** Express/NestJS (I/O heavy)
- **Java:** Spring Boot (enterprise-grade)

### Caching
- **Redis:** In-memory, pub/sub support
- **Memcached:** Simple key-value, faster reads

### Message Queue
- **Kafka:** High throughput, event sourcing
- **RabbitMQ:** Complex routing, guaranteed delivery

## Output Checklist

✔ **Detailed API Specification:** Complete  
✔ **Database Schema:** Designed  
✔ **Code Examples:** Provided  
✔ **Developer-Ready Design:** Documented
