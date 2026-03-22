# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Stock Trading Platform (like Robinhood, Zerodha, Coinbase)

## Core Use Cases

### User Facing
- **View Market:** Real-time Ticker (Price) updates.
- **Place Order:** Buy/Sell Limit and Market orders.
- **Portfolio:** View Holdings and P&L (Profit & Loss).
- **History:** Order history.

### System Facing
- **Matching Engine:** Match Buy orders with Sell orders (if we are the Exchange).
- **Exchange Gateway:** Route orders to NASDAQ/NYSE (if we are a Broker). *Assume Broker model for this design*.
- **Risk Management:** Check Margin availability before placing order.

## Core Features (MVP)

✅ Real-time Price Ticker (WebSocket)  
✅ Order Management System (OMS)  
✅ Risk Management System (RMS)  
✅ Portfolio Service  
✅ Database (ACID for Transactions)  

## Optional Features (Nice-to-Have)

⭐ Options/Futures (Derivatives)  
⭐ Algo Trading API  
⭐ Charts (Candlesticks)  
⭐ IPO Application  

## Scope Boundaries

### In Scope
- Brokerage system (Connecting users to Exchanges).
- Low latency price feeds.
- Atomic balance deductions.

### Out of Scope
- Creating a Stock Exchange (Matching Engine logic is slightly different, but we will touch on it).
- Clearing & Settlement (Post-market clearing).

## Example Clarification Questions

**Q1:** Speed?  
**A:** "Real-time" but we are retail. 100ms-500ms latency is fine. HFT (High Frequency Trading) microsconds not required for Retail App.

**Q2:** Consistency?  
**A:** Strongest. If I sell a stock, I must have it. If I buy, I must have cash.

**Q3:** Hours?  
**A:** Market Hours (9:30 - 4:00). Design for Peak Load at Market Open.

**Q4:** Scale?  
**A:** 10M Users. 1M Concurrent at 9:30 AM.

## User Workflows

### Workflow 1: Market Order (Buy)
```
User clicks Buy 10 AAPL @ Market.
App sends to Server.
RMS checks: Cash Balance > Price * 10.
OMS places order at Exchange.
Exchange confirms execution.
OMS updates Portfolio: +10 AAPL.
OMS updates Ledger: -$1500 Cash.
```

### Workflow 2: Ticker Update
```
Exchange emits price feed (AAPL: 150.05).
Ticker Plant normalizes data.
Broadcasts to 1M connected Websockets.
App updates UI.
```

## Key Challenges specific to Trading
1.  **Thundering Herd:** 9:30 AM Market Open. Everyone logs in and trades at once.
2.  **Concurrency:** Price changes while you are clicking buy. (Slippage).
3.  **Fan-out:** 1 Price change -> Broadcast to 1M users.

## Output Checklist

✔ **Role:** Brokerage system (User -> Agency -> Exchange)  
✔ **Latency:** Ticker fan-out challenge  
✔ **Integrity:** Risk Management (RMS) check pre-trade  
✔ **Load:** 9:30 AM Peak spike
