# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Menu Data Structure and Batching Algorithm

## Menu Data Schema (Document Store)

Relational (SQL) is painful for Menus due to infinite variability (Pizza Toppings, Nested Modifiers).
**NoSQL (MongoDB/Dynamo)** is better.

```json
{
  "_id": "menu_123",
  "restaurant_id": "r_555",
  "sections": [
    {
      "name": "Appetizers",
      "items": [
        {
          "id": "i_10",
          "name": "Wings",
          "price": 10.99,
          "modifier_groups": ["sauces_group", "dip_group"]
        }
      ]
    }
  ],
  "modifier_groups": {
    "sauces_group": {
      "min_select": 1,
      "max_select": 1,
      "options": [
        { "name": "BBQ", "price_delta": 0 },
        { "name": "Buffalo", "price_delta": 0 }
      ]
    }
  }
}
```

## Checkout Validation
When user POSTs cart, must validate (Price didn't change, Options valid).

```python
def validate_cart(cart):
    menu = cache.get(cart.restaurant_id)
    for item in cart.items:
        # Check Item Exists
        menu_item = menu.find(item.id)
        if not menu_item: throw Error("Item unavailable")
        
        # Check Modifiers
        total_price = menu_item.price
        for mod in item.modifiers:
            total_price += mod.price_delta
            
        if abs(total_price - item.client_price) > 0.01:
            throw Error("Price Changed")
```

## Dispatch Algorithm (VRP Lite)

**Goal:** Minimize Total Delivery Time + maximize Orders per Driver.

**Inputs:**
- $O$: Set of pending orders $\{o_1, o_2\}$.
- $D$: Set of available drivers $\{d_1, d_2\}$.
- Cost Function $C(d, o) \rightarrow$ Time.

**Simple Greedy Approach:**
For each order $o$, assign nearest driver $d$.

**Batching Approach (Heuristic):**
1. Identify **Cluster**: Orders $o_1$ and $o_2$ are from same Restaurant (or nearby) and going to nearby Users.
2. Create **Route Bundle**:
   - Route A: $R \rightarrow U_1 \rightarrow R \rightarrow U_2$ (Bad)
   - Route B: $R \rightarrow R \rightarrow U_1 \rightarrow U_2$ (Good - Batched Pickup)
3. Calculate cost of Route B.
4. If (Time for $U_1$ < SLA) AND (Time for $U_2$ < SLA), Assign Bundle to Driver.

## Order State Machine & Idempotency

**Table:** `order_events`
- `event_id` (UUID)
- `order_id`
- `from_state`
- `to_state`

**Logic:**
```sql
-- Accept Order
UPDATE orders 
SET status = 'CONFIRMED' 
WHERE id = 123 AND status = 'PLACED';
-- If row_count == 0, transaction fails (Already cancelled/processed).
```

## Output Checklist

✔ **Schema:** NoSQL Menu structure with Modifiers  
✔ **Validation:** Cart price verification logic  
✔ **Algo:** Batching heuristic (VRP) explained  
✔ **Concurrency:** SQL Optimistic locking for state transitions
