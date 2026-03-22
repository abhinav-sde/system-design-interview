# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Ranking Service

## Performance Requirements

### Latency
- **Write (Update Score):** < 50ms.
- **Read (Get Rank):** < 10ms.
- **Read (Top 100):** < 5ms (Ideally cached).

### Throughput
- **Updates:** 50,000 QPS (Write heavy).
- **Reads:** 500,000 QPS (Read heavy - every dashboard load).

## Scalability

### Data Size
- **Entries:** 10 Million - 100 Million active users.
- **Memory:** `(UserID: 8 bytes + Score: 8 bytes) * 100M` ≈ 1.6 GB.
- *Insight:* High scale leaderboards fit in RAM easily.

## Availability

### Uptime
- **Target:** 99.99%.
- **Ranking:** If Redis fails, fall back to Read-Only Replica.

## Reliability

### Consistency
- **Strong:** If I score 1M points, my rank should update immediately.
- **Ordering:** Ties must be broken deterministically (e.g., First to achieve score is higher).

## Efficiency

### Protocol
- **Redis Protocol:** Efficient for this use case.
- **Batching:** Client can batch updates? Usually no, driven by gameplay events. Server can batch processing.

## Security

### Validation
- **Score Integrity:** Ensure score is possible (e.g., Max score in 1 min is 500. If User sends 5000, reject).
- **Rate Limit:** Prevent one user from spamming score updates.

## Output Checklist

✔ **Memory:** Calculation showing fit-in-RAM feasibility  
✔ **Latency:** Sub-10ms read requirement  
✔ **QPS:** 50k Write / 500k Read profile  
✔ **Integrity:** Tie-breaking and Score validation
