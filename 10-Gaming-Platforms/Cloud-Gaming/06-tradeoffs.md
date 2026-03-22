# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Cloud Gaming

## 1. Protocol: UDP (WebRTC) vs TCP

### Option A: TCP / HTTP (HLS)
**Pros:** Easy, works on all firewalls.
**Cons:** 2-3 seconds latency minimum.
**Verdict:** Impossible for gaming.

### Option B: Custom UDP vs WebRTC
**Pros (WebRTC):** Browser native. No plugin needed (`stadia.com` works in Chrome).
**Pros (Custom):** More control.
**Verdict:** **WebRTC** is the winner for accessibility.

## 2. Encoding: Speed vs Quality

### Option A: High Quality (Slow)
**Pros:** Looks beautiful.
**Cons:** Adds 20ms latency.
**Verdict:** **Low Latency** preset. We accept some blur during motion to keep latency < 10ms.

## 3. Deployment: Public Cloud vs Custom Edge

### Option A: AWS/GCP Regions
**Pros:** Flexibility.
**Cons:** Too few regions (latency). High bandwidth costs.

### Option B: Custom ISP Peering (Netflix Open Connect model) - (Chosen)
**Pros:** Put servers *inside* ISP datacenters (Comcast/AT&T).
**Cons:** Hardware logistics.
**Verdict:** Essential for the "last mile" latency.

## 4. Business Model: Subscription vs Pay-Per-Hour

### Economics
- GPU costs $0.50 / hour (Electricity + Hardware amortized).
- Subscription $10/month.
- **Break-even:** If user plays > 20 hours/month, we lose money.
- **Tradeoff:** Oversubscription is key. Hope casuals subsidize hardcore gamers.

## Output Checklist

✔ **Protocol:** WebRTC browser advantage  
✔ **Tuning:** Latency over Quality prioritization  
✔ **Infra:** ISP Peering vs Cloud Regions tradeoff  
✔ **Economics:** GPU Cost viability analysis
