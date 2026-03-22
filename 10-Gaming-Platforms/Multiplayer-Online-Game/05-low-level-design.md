# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Netcode and Lag Compensation

## 1. Network Protocol (Reliable UDP)

**Problem:** UDP packet loss happens.
- **Movement:** Loss ok. Next packet corrects position.
- **Heal/Shoot:** Loss NOT ok. Need "Reliability".

**Solution:** Custom Layer over UDP (e.g., ENet, RakNet).
- **Unreliable Channel:** For Position (Player X,Y,Z).
- **Reliable Channel:** For Events (Player Died, Gun Reloaded). Implements ACKs and Retries slightly faster than TCP.

## 2. Lag Compensation (Rewind)

**Scenario:**
- Server time: T=100.
- Client A (Ping 100ms) sees Enemy at T=50.
- Client A fires at Enemy.
- Server receives "Fire" at T=150. Enemy is long gone.

**Algorithm:**
1. Server buffer: Stores history of past 1 second (`Time -> Position`).
2. Server receives: "Shot at Time T=50".
3. Server **Rewinds**: Looks up Enemy pos at T=50.
4. Raycast: Did bullet hit Enemy at T=50?
5. **Verdict:** Hit. (Even though Enemy is safe at T=150).
- *Tradeoff:* "Getting shot behind walls". (High ping player A kills low ping B who thought they were safe).

## 3. State Replication: Delta Compression

**Snapshot:** Sending full world state (100 players * 100 bytes) = 10KB.
**Frequency:** 60 times/sec = 600 KB/sec per player. Too high.

**Optimization (Delta):**
- Client ACK'd "Snapshot #50".
- Server generates "Snapshot #51".
- Server sends: `Diff(#51 - #50)`.
- If Player hasn't moved, diff is 0 bits.
- **Interest Management:** Only send data for players within 100m radius (Grid/Quadtree Spatial Partitioning).

## 4. Matchmaking Logic

**Buckets:**
- Region (EU, NA, ASIA).
- Game Mode (Solo, Squad).
- Skill (Elo 1000-1200).

**Expansion:**
- If wait_time > 1 min: Expand Elo range (1000-1400).
- If wait_time > 3 min: Merge Regions? (Maybe not, lag issue).

## Output Checklist

✔ **Netcode:** Reliable UDP concept  
✔ **Physics:** Server-side Rewind algorithm explained  
✔ **Bandwidth:** Delta Compression and Area of Interest (AoI)  
✔ **Matchmaking:** Bucket expansion logic
