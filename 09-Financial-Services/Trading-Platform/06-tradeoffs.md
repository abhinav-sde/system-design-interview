# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Trading

## 1. Decimal Precision

### Option A: Float/Double
**Pros:** Native hardware support. Fast.
**Cons:** Accuracy errors.
**Verdict:** Use **Decimal (Software)** or **Long (Cents/Micros)**.

## 2. Garbage Collection: Java/Go vs C++ / Rust

### Option A: Managed (Java/Go)
**Pros:** Easy to write.
**Cons:** GC Pauses. Stop-the-world for 100ms = Millions lost.
**Verdict:** Core Matching Engine / Exchange Gateway uses **C++ / Rust** (Zero GC). Web API uses Java/Go.

## 3. Ticker Transport: TCP vs UDP (Multicast)

### Option A: TCP
**Pros:** Reliable. Ordered.
**Cons:** Head-of-line blocking. Slower.
**Verdict:** For Retail App (Internet) -> **TCP/WebSocket**.

### Option B: UDP Multicast
**Pros:** Lowest latency.
**Cons:** Packet loss. Network boundaries.
**Verdict:** For Internal Data Center (Exchange -> Broker) -> **UDP Multicast**.

## 4. Availability vs Consistency

### CAP Theorem
**Choice:** **CP** (Consistency/Partition Tolerance).
**Rationale:** If network splits, we CANNOT accept orders. Better to be down than to sell stock you don't have.
**Tradeoff:** During partition, reject trades.

## Output Checklist

✔ **Language:** C++ vs Java GC Latency implications  
✔ **Network:** UDP Multicast (Internal) vs TCP (Public)  
✔ **CAP:** CP system justification  
✔ **Datatypes:** Precision handling
