# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Real-Time Messaging App (like WhatsApp, Telegram, Messenger)

## Core Use Cases

### One-on-One Chat
- Send text, images, videos, audio notes
- Read receipts (Sent, Delivered, Read)
- Typing indicators
- Online presence (Last seen)

### Group Chat
- Create groups (up to 1000 members)
- Add/Remove members
- Admin privileges
- Group message broadcasting

### Privacy & Security
- End-to-End Encryption (E2EE)
- Block users
- Disappearing messages

### Data Sync
- Multi-device support (Mobile + Web/Desktop)
- Chat backup/restore
- Offline support (queue messages)

## Core Features (MVP)

✅ 1:1 Text Chat  
✅ Sent/Delivered/Read status  
✅ Image sharing  
✅ User presence  
✅ Offline capability (Store & Forward)  
✅ Push notifications  

## Optional Features (Nice-to-Have)

⭐ Voice/Video Calls (VoIP)  
⭐ Live location sharing  
⭐ Channels (Broadcast)  
⭐ Stickers/GIFs  
⭐ Chatbots  
⭐ Status updates (Stories)  

## Scope Boundaries

### In Scope
- Real-time message delivery infrastructure
- Connection management (WebSocket)
- Message storage (device vs server)
- Encryption key exchange

### Out of Scope
- VoIP Media Relay (Separate system - WebRTC/TURN)
- Social feed features
- Payment integrations (Complex regulatory)

## Example Clarification Questions

**Q1:** Is it persistent storage (Messenger) or ephemeral (Snapchat)?  
**A:** Persistent. Users expect chat history on new devices (Telegram model) OR Local-first with backup (WhatsApp model). Let's aim for **Hybrid/Telegram style** (Server storage) as it's harder to design but richer features.

**Q2:** Does it support End-to-End Encryption (E2EE)?  
**A:** Yes, mandatory for 1:1 chats.

**Q3:** How large are groups?  
**A:** Max 200, but design needs to scale to 1000s.

**Q4:** Scale?  
**A:** 100M Active Users. Billions of messages/day.

## User Workflows

### Workflow 1: Send Message (Online)
```
User A → WebSocket → Server → WebSocket → User B
User B → Ack → Server → Update DB status
```

### Workflow 2: Send Message (Offline)
```
User A → WebSocket → Server → User B Offline
Server → Store in Offline Queue (DB) → Send Push Notification
User B Connects → Server flushes Queue
```

### Workflow 3: Multi-Device Sync
```
Phone sends message → Server syncs to Desktop session
Both devices show "Sent" status
```

## Output Checklist

✔ **Real-time:** WebSocket focus  
✔ **Status:** Read receipt flow defined  
✔ **Storage:** Persistent history focus  
✔ **Security:** E2EE requirement
