# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Competitive Gaming

## Performance Requirements

### Latency
- **End-to-End:** < 50ms (Ideal). < 100ms (Playable).
- **Tick Rate:** 60 Hz (Server updates 60 times/sec). 128 Hz for Pro play.
- **Jitter:** Must be minimized. 10ms jitter is worse than 50ms stable lag.

### Throughput
- **Bandwidth:** ~50 KB/sec per player (Snapshot data).
- **Packets:** High PPS (Packets Per Second). 60 up / 60 down.

## Scalability

### Compute
- **CPU Bound:** Game logic (Physics, Hitscan) is CPU heavy.
- **Instance Density:** One EC2 instance can host ~10-50 matches depending on game complexity.

## Availability

### Uptime
- **Target:** 99.9% (Games can crash, but Lobby shouldn't).
- **Graceful degradation:** If Matchmaker fails, existing games continue.

## Reliability

### Data Integrity
- **State:** Ephemeral. If server crashes, match is void.
- **Stats:** Persistent. Win/Loss must be recorded reliably.

## Fairness (Security)

### Anti-Cheat
- **Trust No One:** Client sends Inputs (`Move Fwd`), not Coordinates (`I am at 10,10`).
- **Validation:** Server clamps speed (Speedhack check).
- **Encryption:** DTLS (Datagram TLS) to prevent packet spoofing.

## Efficiency

### Protocol
- **UDP:** Mandatory.
- **Compression:** Delta Compression (Only send what changed).
- **Protocol:** Custom Binary / FlatBuffers. JSON is banned.

## Output Checklist

✔ **Tick Rate:** 60Hz requirement  
✔ **Bandwidth:** 50KB/s constraint per user  
✔ **Security:** "Trust No One" input validation  
✔ **Resilience:** Ephermeral match state vs Persistent stats
