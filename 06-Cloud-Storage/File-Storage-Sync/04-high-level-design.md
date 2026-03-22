# Step 4 → High Level Design (HLD)

## Goal
System architecture for File Storage Service

## Architecture Diagram

```
       ┌───────────────┐
       │ Desktop Client│
       │ (Watcher/Sync)│
       └───────▲───────┘
               │
      ┌────────┴─────────┐
      │                  │
┌─────▼──────┐    ┌──────▼───────┐
│Block Server│    │Metadata Svc  │ ◄──── Orchestrates Namespace
│(Data)      │    │(API Gateway) │
└─────┬──────┘    └──────┬───────┘
      │                  │
┌─────▼──────┐    ┌──────▼───────┐
│Cloud Store │    │Meta DB       │
│(S3 / GCS)  │    │(Sharded SQL) │
└────────────┘    └─────┬────────┘
                        │
                  ┌─────▼────────┐
                  │Notification  │ ◄──── "File Updated"
                  │Service       │
                  └──────────────┘
```

## Component Breakdown

### 1. Desktop Client (The Engine)
- **Watcher:** Monitors OS file system events.
- **Chunker:** Splits large files into 4MB chunks.
- **Hasher:** SHA-256 of every chunk for Dedup.
- **Queue:** Priority queue for uploads (Small text files > Big movies).

### 2. Block Server (The Heavy Lifter)
- **Interface:** Presigned URLs to S3, or direct streaming.
- **Dedup Logic:** Check `HasBlock(hash)`. If yes, skip upload. increment ref_count.
- **Security:** Encrypts blocks before writing to S3.

### 3. Metadata Service (The Brain)
- **Responsibilities:**
  - File System Tree (Folders).
  - Permissions (ACLs).
  - Version History.
- **Commit:** Updates DB only after Block Server confirms chunks are safe.

### 4. Notification Service
- **Type:** Long Polling / WebSocket.
- **Msg:** "User A updated Folder X".
- **Action:** Client B wakes up and syncs.

## Data Flows

### Flow: Uploading a File (10MB)
1. **Client** splits file: Chunk A (4MB), Chunk B (4MB), Chunk C (2MB).
2. **Client** calc Hashes: $H_a, H_b, H_c$.
3. **Client** asks Meta Svc: "Do you have $H_a, H_b, H_c$?"
4. **Meta Svc** checks DB/Cache.
   - "Have A" (Dedup).
   - "Need B, C".
5. **Client** uploads B, C to **Block Server**.
6. **Block Server** stores to S3. Returns OK.
7. **Client** calls Meta Svc: "Commit File `doc.pdf` with blocks $[H_a, H_b, H_c]$".
8. **Meta Svc** updates Namespace DB.
9. **Meta Svc** publishes event to **Notification Svc**.

### Flow: Downloading
1. Client receives Notification.
2. Requests Metadata for `doc.pdf`.
3. Receives List of Block Hashes.
4. Downloads Blocks from Block Server/S3 in parallel.
5. Reconstructs file locally.

## Output Checklist

✔ **Architecture:** Separation of Block Data vs Metadata  
✔ **Client:** Chunking/Hashing logic responsibility  
✔ **Flow:** Upload flow with Dedup optimization  
✔ **Comms:** Notification service for Real-time sync
