# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for WebRTC and Network Traversal

## Dealing with Firewalls (NAT Traversal)
Direct P2P/UDP is blocked by most home routers (NAT).
**ICE (Interactive Connectivity Establishment):**
Protocol to find a path.
1.  **STUN Server:** "Who am I?" Client ping STUN. STUN reply: "You are Public IP 5.5.5.5:9000".
    - Works for 80% of users.
2.  **TURN Server (Relay):** If STUN fails (Symmetric NAT / Corp Firewall), route traffic *through* a Relay server.
    - Expensive (Server pays bandwidth).
    - Last resort fallback.

## UDP Reliability Mechanisms
Since we don't have TCP ACKs, we need custom reliability:
1.  **NACK (Negative Ack):** Receiver says "I missed packet 50!". Sender re-transmits 50.
2.  **FEC (Forward Error Correction):** Sender adds redundancy. "Here is packet 1, 2, 3, and a parity packet P". If 2 is lost, calculate it from 1,3,P.
3.  **PLI (Picture Loss Indication):** "I lost everything, screen is gray. Please send full Keyframe (I-Frame)".

## Simulcast Implementation
**Client Uploads:**
- Layer 0: 180p, 100kbps
- Layer 1: 360p, 500kbps (dependent on L0?) -> No, usually Simulcast is independent streams. SVC (Scalable Video Coding) is dependent layers.
- Layer 2: 720p, 1.5Mbps

**SFU Logic:**
```python
class SFU_Router:
    def on_packet(self, packet, sender_id):
        layer = packet.layer # 0, 1, or 2
        for subscriber in self.subscribers[sender_id]:
             target_layer = subscriber.requested_quality
             if layer == target_layer:
                 self.forward(packet, subscriber.ip)
```
**Bandwidth Estimation (BWE):**
Receiver calculates packet arrival rate. Tells Sender "I can only handle 500kbps". Sender drops to Layer 1.

## Cascading (Global Mesh)
Zoom optimization.
- **Problem:** 10 US users, 10 EU users.
- **Naive:** All connect to US server. EU users lag.
- **Cascade:** 
  - US Users -> US SFU.
  - EU Users -> EU SFU.
  - US SFU <-> EU SFU (High Speed Backbone).
  - Only send *active speaker* streams across the backbone to save cost.

## Output Checklist

✔ **NAT:** STUN/TURN/ICE explained clearly  
✔ **NACK/FEC:** Reliability over UDP  
✔ **Codecs:** Simulcast vs SVC distinction  
✔ **Optimization:** Global Backbone Cascading logic
