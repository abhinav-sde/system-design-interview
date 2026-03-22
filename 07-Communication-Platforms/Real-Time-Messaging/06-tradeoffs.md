# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for Messaging

## 1. Protocol: WebSocket vs XMPP vs MQTT

### Option A: XMPP (WhatsApp original)
**Pros:** Standard, decentralized, rich features.
**Cons:** XML is verbose (Bandwidth heavy).
**Verdict:** WhatsApp customized XMPP to use binary tokens.

### Option B: WebSocket + JSON (Slack)
**Pros:** Easy to dev. Web friendly.
**Cons:** JSON overhead.
**Verdict:** Good for enterprise apps.

### Option C: MQTT (Facebook Messenger)
**Pros:** Created for low-bandwidth IoT. Zero overhead. Extremely battery efficient.
**Verdict:** Best for mobile consumer apps.

## 2. History Storage: Client vs Server

### Option A: Client Side Only (Signal/Old WhatsApp)
**Pros:** Privacy. Server costs $0.
**Cons:** Lost phone = Lost history. No multi-device sync.

### Option B: Server Side (Telegram/Messenger/Slack) - (Chosen)
**Pros:** Seamless sync. Searchable forever.
**Cons:** **Privacy risk** (Server has keys). **Cost** (Storing PB of data).
**Mitigation:** E2EE stored on server (We store the blob, but can't read it).

## 3. Consistency: Check-on-send vs Optimistic

### Option A: Check-on-send
Wait for Server ACK before showing bubble.
**Pros:** Truthful.
**Cons:** Laggy feel.

### Option B: Optimistic UI - (Chosen)
Show user message immediately with "Clock" icon. Background upload.
**Pros:** Feels instant.
**Cons:** Handling failure ("Message failed to send") is complex UI state.

## 4. Push vs Pull for Delivery

### Option A: Pull (Polling)
Client asks "Any new msg?" every 10s.
**Pros:** Simple server.
**Cons:** Battery drain. Latency.

### Option B: Push (Persistent Socket) - (Chosen)
Server pushes bits down the pipe.
**Pros:** Real-time. Efficient.
**Cons:** Capacity (C10M problem). Requires managing millions of stateful connections.

## Output Checklist

✔ **Protocol:** MQTT/WebSocket vs XMPP analysis  
✔ **Storage:** Privacy vs Convenience tradeoff in history storage  
✔ **UX:** Optimistic UI rationale  
✔ **Delivery:** Push vs Pull justification for battery life
