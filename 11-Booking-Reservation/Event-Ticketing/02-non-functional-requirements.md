# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Ticketmaster-like Service

## Performance Requirements

### Latency
- **Normal Load:** < 200ms.
- **Peak Load (Queue):** Indefinite wait time, but feedback "You are #5000 in line" must be instant.
- **Seat Lock:** < 100ms.

### Throughput
- **QPS:** 1 Million QPS hitting the "Landing Page" / Queue.
- **TPS:** 1000 TPS (Booking completion). DB can't handle 1M TPS, hence the Queue throttles it.

## Scalability

### Database
- **Hot vs Cold:** Active events are Hot. Past events are Cold.
- **Sharding:** Shard by `EventID`. All seats for Concert X on one shard? Hotspot risk. Maybe Shard by `SectionID` for Stadiums.

## Availability

### Uptime
- **Target:** 99.99%.
- **Disaster:** System crash during "On-Sale" is a PR nightmare.

## Reliability

### Data Integrity
- **Locking:** Distributed Locks (Redis) vs DB Locks.
- **Payment Sync:** If payment fails, release seat IMMEDIATELY for next user.

## Fairness

### Queue Logic
- **FIFO:** First In First Out? Or Random for everyone arriving before 10 AM? (Usually Random to prevent "fast connection" advantage).
- **Bot Detection:** Captcha analysis in Queue.

## Efficiency

### Rendering
- **Seat Map:** Vector (SVG) rendered on Client. Server sends state `[1:0, 2:1, ...]` (Bitmask). Sending HTML for 50k seats crashes browser.

## Output Checklist

✔ **Throttling:** Queue as a rate-limiting mechanism  
✔ **Rendering:** Client-side vector rendering for seat maps  
✔ **Fairness:** Randomized Pre-Queue logic  
✔ **Sharding:** Hotspot risk of single-event sharding
