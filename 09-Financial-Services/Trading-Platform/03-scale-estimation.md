# Step 3 → Estimate Scale

## Goal
Estimate capacity for Trading App

## Traffic Estimation

### User Base
- **Total:** 10 Million.
- **Active:** 1 Million (Concurrent at Open).

### Order Volume
- **Avg:** 5 orders/user/day? No, active traders do 50, passive do 0.
- **Total:** 20 Million orders/day.
- **Peak TPS:** All volume happens in first 15 mins.
- **Rate:** 20,000 Orders/sec peak.

### Market Data (The Beast)
- **Symbols:** 5,000 Stocks.
- **Updates:** Avg 2 updates/sec per stock. Active stocks (TSLA) 100 updates/sec.
- **Inbound Ticks:** ~50,000 messages/sec.
- **Outbound Ticks:** 50,000 * 1M users ?? = 50 Billion msgs/sec.
- *Insight:* Impossible to send every tick to every user.
- *Optimization:* **Throttling/Conflation**. Send GUI update max 1 time per second per stock. Snapshotting.

## Storage Estimation

### Daily Ledger
- **Orders:** 20M rows.
- **Trades:** 10M rows.
- **Size:** 20GB/day.
- **Yearly:** 7TB. (Standard DB scale).

### Tick History (Candle Charts)
- We store 1-minute aggregates, not raw ticks.
- 5000 stocks * 400 minutes * 1 row = 2M rows/day. Tiny.

## Output Checklist

✔ **Ticker Load:** The "Fan-out" explosion (50k In -> 50B Out) identified  
✔ **Optimization:** Conflation/Throttling necessity  
✔ **Writes:** 20k Order TPS (High but manageable)  
✔ **Peak:** Focus on the "Market Open" burst
