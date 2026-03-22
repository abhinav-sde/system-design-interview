# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for RMS and Ticker Fan-out

## 1. Risk Management System (RMS)

**Problem:** Checking DB balance takes 10ms. Too slow for HFT/Peak Load.
**Solution:** **In-Memory Sharded Cache**.
- Load User Balance + Holdings into RAM at Login.
- **Sharding:** Partition by UserID.
- **Locking:** Single-threaded processing per UserID (Actor Model / LMAX Disruptor) ensures no race conditions without Mutex overhead.

**Logic:**
```python
def on_order(order):
    user_state = memory_store.get(order.user_id)
    if user_state.free_cash >= order.value:
        user_state.free_cash -= order.value
        user_state.blocked_cash += order.value
        return APPROVED
    return REJECTED
```

## 2. Ticker Subscription (PubSub)

**Problem:** 1M users. Some watch AAPL, some watch GOOG.
**Naive:** Send all ticks to everyone. (Bandwidth death).
**Smart:** **Topic-based Subscription.**

**WebSocket Handshake:**
- Client: `Sub { "AAPL", "TSLA" }`
- Server: Maps `SocketID -> [AAPL, TSLA]`.

**Dispatch Loop:**
- Redis PubSub receives AAPL.
- Server iterates: `GetSocketsWatching("AAPL")`.
- Pushes frame.
- **Optimization:** **Bitmasks**.
  - If distinct stocks < 64 (unlikely).
  - Use **Tries** or **HashMap** of `Stock -> List<Socket>`.

## 3. Order Matching Engine (If building an Exchange)

*Note: For a broker, we just route. But if interviewed for an Exchange:*
**LMAX Disruptor Pattern:**
- Ring Buffer.
- Single Writer (Linear processing).
- Zero Copy.
- Can handle 6M TPS on a single thread.
- Avoids Context Switching and Lock Contention.

## Output Checklist

✔ **RMS:** In-memory Actor Model for concurrency free performance  
✔ **Ticker:** Topic-based filtering logic  
✔ **Architecture:** LMAX Disruptor pattern (Exchange design bonus)  
✔ **Routing:** Socket mapping strategy
