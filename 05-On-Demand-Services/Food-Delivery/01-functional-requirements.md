# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Food Delivery Service (like DoorDash, Zomato, UberEats)

## Core Use Cases

### Customer
- **Browse:** View Restaurants list, Menus.
- **Order:** Add items to cart -> Checkout.
- **Track:** Real-time status (Preparing / Picked Up / Map).

### Restaurant (Merchant)
- **Menu Mgmt:** Update items, prices, out-of-stock.
- **Order Mgmt:** Tablet app to Accept/Decline orders.
- **Status:** Mark "Ready for Pickup".

### Courier (Dasher)
- **Dispatch:** Receive Delivery offer.
- **Workflow:** Navigate to Store -> Verify Order -> Navigate to User -> Photo Proof.

## Core Features (MVP)

✅ 3-Sided Marketplace (User-Rest-Courier)  
✅ Menu Search & Indexing  
✅ Shopping Cart (Stateful)  
✅ Dispatch Engine (Batching support)  
✅ Payment Integration  

## Optional Features (Nice-to-Have)

⭐ Group Ordering  
⭐ Scheduled Deliveries  
⭐ "Double Dash" (Add convenience store item to food order)  
⭐ Loyalty Programs  

## Scope Boundaries

### In Scope
- Hyper-local delivery (< 10km radius).
- Complex Menu structures (Options/Add-ons).
- Logistics coordination.

### Out of Scope
- White-label logistics.
- Reviews/Social feed (Secondary).

## Example Clarification Questions

**Q1:** Latency?  
**A:** "Freshness" is key. Food gets cold. Delivery time < 45 mins.

**Q2:** Dispatch Logic?  
**A:** Can a driver take 2 orders? Yes (Batching) if users are neighbors.

**Q3:** Consistency?  
**A:** Menu: Eventual ok. Order Status: Strong required. Payment: Strong required.

**Q4:** Scale?  
**A:** 50M Users. 500k Restaurants. 1M Drivers.

## User Workflows

### Workflow 1: Placing Order
```
User searches "Pizza".
Adds "Pepperoni" to Cart.
Checkout -> Payment Auth.
Order Created (State: PLACED).
Notification sent to Restaurant Tablet.
```

### Workflow 2: Dispatch (The complexity)
```
Restaurant accepts order -> "Prep time: 15 mins".
System calculates: Driver needs 10 mins to reach store.
Wait 5 mins... Then Dispatch Driver.
(Goal: Just-in-Time arrival. Don't make driver wait).
```

## Key Differences from Ride-Sharing
1.  **3-Party vs 2-Party:** Restaurant is the 3rd node.
2.  **State Machine Complexity:** Prep time adds variable delays. Ride-sharing is immediate.
3.  **Batching:** Drivers often carry 2-3 orders. Rides usually carry 1 group.

## Output Checklist

✔ **3-Sided:** User, Vendor, Courier personas  
✔ **Just-in-Time:** Dispatch logic based on Prep Time  
✔ **Batching:** Explicit support for multi-order handling  
✔ **Menu:** Complex data structure noted
