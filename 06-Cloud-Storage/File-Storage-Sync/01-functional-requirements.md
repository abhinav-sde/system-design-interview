# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Cloud File Storage & Sync Service (like Dropbox, Google Drive, OneDrive)

## Core Use Cases

### User Facing
- **Upload/Download:** Store files in the cloud.
- **Sync:** drag file to "Dropbox Folder" on Laptop A -> appears on Laptop B.
- **Sharing:** Generate public link or share with email.
- **Versioning:** Restore previous versions of a file.

### System Facing
- **Namespace Management:** Hierarchical folder structure (`/MyDocs/Resume.pdf`).
- **Deduplication:** Save space by not storing duplicate content.
- **Trash:** Soft delete with 30-day retention.

## Core Features (MVP)

✅ Desktop Client (Watcher/Syncer)  
✅ Chunked Upload (Resumable)  
✅ Metadata Database (File System Tree)  
✅ Block Storage (S3)  
✅ Offline Mode (Edit offline, sync later)  

## Optional Features (Nice-to-Have)

⭐ Full Text Search (OCR)  
⭐ Team Folders (Permissions)  
⭐ Selective Sync (Placeholders)  
⭐ Delta Sync (Only upload changed bytes)  

## Scope Boundaries

### In Scope
- Personal Storage + Sharing.
- Sync logic.
- Desktop and Web clients.

### Out of Scope
- Collaborative Editing (Google Docs) - Separate System.
- Photo Gallery features (Google Photos) - Separate System.

## Example Clarification Questions

**Q1:** File Size Limits?  
**A:** Support large files (up to 50 GB).

**Q2:** Consistency?  
**A:** Strong Consistency for Metadata (Looking at folder listing). Eventual Consistency for File Content sync (Laptop B might take 1 min to download).

**Q3:** Deduplication?  
**A:** Yes, across the *entire* system (Global Dedup). If User A uploads `Batman.mkv` and User B uploads same file, store it once.

**Q4:** Scale?  
**A:** 500 Million Users. 50 Billion Files.

## User Workflows

### Workflow 1: Add File (Sync)
```
User drags `report.docx` to local folder.
Client hashes file -> Checks with Server "Do you have this?".
If Server says "No" -> Client uploads chunks.
Server commits metadata -> "File Added".
Server notifies Client B via WebSocket.
Client B downloads file.
```

### Workflow 2: Edit File
```
User opens `notes.txt`, adds one line, saves.
Client calculates diff (Delta).
Uploads only the changed chunk.
Server updates version `v1` -> `v2`.
```

## Key Challenges specific to File Sync
1.  **Metadata Scale:** Storing 500 Billion file objects in a DB is harder than storing the blob data.
2.  **Bandwidth:** Syncing massive files efficiently.
3.  **Concurrency:** User A and User B edit same file offline. (Conflict Resolution).

## Output Checklist

✔ **Sync:** Core mechanism (Desktop watcher) defined  
✔ **Dedup:** Global deduplication requirement  
✔ **Versioning:** History support identified  
✔ **Scale:** Metadata bottleneck (Namespace) acknowledged
