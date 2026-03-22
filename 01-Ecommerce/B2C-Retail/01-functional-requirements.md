# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a B2C E-commerce Platform (like Amazon, Flipkart)

## Core Use Cases

### User Management
- User registration and authentication
- User profile management
- Address book management
- Wishlist management

### Product Browsing
- Browse products by category
- Search products with filters
- View product details (images, descriptions, reviews)
- Product recommendations

### Shopping Cart
- Add/remove items to cart
- Update quantities
- Save cart for later
- Apply discount coupons

### Order Management
- Place orders
- Multiple payment options
- Order tracking
- Order history
- Cancel/return orders

### Reviews & Ratings
- Rate products
- Write reviews
- View other user reviews

## Core Features (MVP)

✅ User authentication  
✅ Product catalog with search  
✅ Shopping cart  
✅ Checkout and payment  
✅ Order management  
✅ Basic inventory management  

## Optional Features (Nice-to-Have)

⭐ Product recommendations  
⭐ Real-time inventory updates  
⭐ Flash sales / deals  
⭐ Seller dashboard  
⭐ Advanced analytics  
⭐ Multiple warehouses  
⭐ Subscription services  

## Scope Boundaries

### In Scope
- Customer-facing application
- Core shopping flow
- Payment integration
- Inventory management
- Order fulfillment

### Out of Scope
- Logistics/delivery partner integration (assumed external)
- Seller onboarding (admin only)
- Customer service chatbot
- Advanced fraud detection

## Example Clarification Questions

**Q1:** Who are the primary users?  
**A:** End customers shopping online

**Q2:** What actions can users perform?  
**A:** Browse, search, add to cart, checkout, track orders

**Q3:** What is MVP vs nice-to-have?  
**A:** MVP = Basic shopping flow; Nice-to-have = Recommendations, flash sales

**Q4:** Any geographical constraints?  
**A:** Initially single country, multi-region support later

**Q5:** Do we support guest checkout?  
**A:** Yes, but order tracking requires account

## User Workflows

### Workflow 1: Browse and Purchase
```
User → Browse Category → Search Product → View Details → 
Add to Cart → Checkout → Payment → Order Confirmation
```

### Workflow 2: Track Order
```
User → Login → Orders → Select Order → View Status → Track Shipment
```

### Workflow 3: Return Product
```
User → Orders → Select Order → Request Return → 
Admin Approval → Refund Processing
```

## Output Checklist

✔ **Feature List:** Complete  
✔ **Scope Boundaries:** Defined  
✔ **User Workflows:** Documented  
✔ **Clarification Questions:** Answered
