# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Real-Time Messaging App (like WhatsApp, Discord, Slack, Messenger)

## Core Use Cases

### User Facing
- **1-on-1 Chat:** Send text/images to another user.
- **Group Chat:** Chat with N users (Small groups < 500).
- **Presence:** Online/Offline/Typing status.
- **Sent/Read Receipts:** One check (Sent), Double check (Delivered), Blue check (Read).
- **Multi-Device:** Logged in on Phone + Laptop sync.

### System Facing
- **Push Notifications:** Wake up device when app is backgrounded.
- **Offline Queuing:** Store messages if user is disconnected.

## Core Features (MVP)

✅ Persistent Connection (WebSocket/TCP)  
✅ Message Storage (History)  
✅ User Graph (Friends/Contacts)  
✅ Media Upload (Images/Video)  
✅ End-to-End Encryption (E2EE) - *Optional depending on "Slack vs WhatsApp" focus, but we will include it for WhatsApp style.*

## Optional Features (Nice-to-Have)

⭐ Channels (Discord style - unlimited members)  
⭐ Voice/Video Calls (WebRTC signaling)  
⭐ Stickers/GIFs  
⭐ Chat Search  
⭐ Disappearing Messages  

## Scope Boundaries

### In Scope
- Text and small media file exchange.
- Real-time delivery.
- History syncing.

### Out of Scope
- News Feed (Statuses).
- Payment integration.
- AI Chatbots (unless requested).

## Example Clarification Questions

**Q1:** 1:1 vs Group Chat?  
**A:** Both. Max group size 256.

**Q2:** Ephemeral or Permanent?  
**A:** WhatsApp permanently stores history on *Client*, but deletes from Server after delivery. Discord stores forever on *Server*.
*Decision:* We will design for **Server-Side History** (Slack/Messenger style) as it's a harder storage problem to interview for.

**Q3:** End-to-End Encryption?  
**A:** High priority feature for personal messaging.

**Q4:** Scale?  
**A:** 2 Billion Users. 100 Billion messages/day.

## User Workflows

### Workflow 1: Send Message
```
User A types "Hello".
Client Encrypts -> `Enc("Hello")`.
Sends to Server via WebSocket.
Server Stores to "Messages DB".
Server finds User B's connection.
Pushes `Enc("Hello")` to User B.
User B sends "Ack" -> Server updates "Delivered" status.
```

### Workflow 2: User comes Online
```
User B opens app after 2 days.
Establishes WebSocket.
Server queries "Undelivered Messages".
Pushes 50 pending messages.
Deletes from "Pending Queue".
```

## Key Challenges specific to Messaging
1.  **Strict Ordering:** "Hello" must appear before "How are you?".
2.  **Battery:** Maintaining persistent connections kills mobile battery.
3.  **Fan-out:** 1 person messages a 1000-person group -> 1000 writes/pushes.

## Output Checklist

✔ **Type:** Server-side history (Slack style) chosen for scaling depth  
✔ **Protocol:** Persistent connection requirement  
✔ **Features:** Read receipts + Multi-device sync  
✔ **Security:** E2EE requirement noted
