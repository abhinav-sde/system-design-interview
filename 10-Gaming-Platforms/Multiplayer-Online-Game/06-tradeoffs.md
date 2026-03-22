# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Gaming

## 1. Protocol: UDP vs TCP

### Option A: TCP
**Pros:** Easy. Reliable. Ordered.
**Cons:** **Head-of-Line Blocking**. If packet 1 drops, packet 2, 3, 4 wait. 200ms spike.
**Verdict:** **UDP** is mandatory for real-time physics.

## 2. Architecture: P2P vs Dedicated Server

### Option A: Peer-to-Peer (CoD Modern Warfare 2 logic)
**Pros:** Cheap. No server costs. One player is "Host".
**Cons:** **Host Advantage** (0 ping). **Cheating** (Host can hack). Host migration if host quits.
**Verdict:** Competitive games use **Dedicated Servers**.

## 3. Hit Detection: Client-side vs Server-side

### Option A: Client-side ("I hit him")
**Pros:** Feels good for shooter. "What you see is what you get".
**Cons:** Trust issue. User can send `Hit(Head)` packet without aiming.
**Verdict:** **Server-side** with Rewind. Trust the server.

## 4. Tick Rate: 20Hz vs 60Hz vs 128Hz

### Option A: 20Hz (Minecraft/Apex Legends)
**Pros:** Cheap CPU. Lower bandwidth.
**Cons:** Sluggish. "Super bullets" (multiple hits register in one frame).

### Option B: 60Hz / 128Hz (Valorant/CS:GO)
**Pros:** Precise. Competitive.
**Cons:** Expensive execution. Bandwidth heavy.
**Verdict:** 60Hz is standard standard. 128Hz for eSports.

## Output Checklist

✔ **Protocol:** TCP Blocking explained  
✔ **Fairness:** Dedicated Server vs P2P limits  
✔ **Trust:** Server-side hit detection requirement  
✔ **Performance:** Tick Rate trade-offs (Cost vs Precision)
