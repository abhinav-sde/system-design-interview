# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Metadata Schema and Sync Algorithm

## Metadata Schema (Sharded SQL)

We need to store a Tree Structure.
**Namespace DB:**

```sql
CREATE TABLE objects (
    obj_id BIGINT PRIMARY KEY,
    parent_id BIGINT, -- Index this for "List Folder"
    owner_id BIGINT,
    is_folder BOOLEAN,
    name VARCHAR(255),
    latest_version BIGINT,
    permissions JSONB
);

CREATE TABLE file_versions (
    version_id BIGINT PRIMARY KEY,
    obj_id BIGINT,
    created_at TIMESTAMP,
    block_list JSONB -- ["hash1", "hash2", "hash3"]
);

CREATE TABLE blocks (
    block_hash CHAR(64) PRIMARY KEY, -- SHA-256
    s3_path VARCHAR,
    size INT,
    ref_count INT -- For Garbage Collection
);
```

**Sharding Strategy:**
Sharding by `size` or `hash` destroys hierarchy query `SELECT * FROM objects WHERE parent_id = X`.
**Solution:** Metastore (Edge DB / Tau/ CockroachDB).
OR: Shard by `ROOT_FOLDER_ID`. All files in a Shared Folder live on same shard.

## Sync Protocol: Differential Sync

**Scenario:** Changing 1 word in a 10MB file.
**Rabin Fingerprinting (Rolling Hash):**
Instead of fixed 4MB chunks, use Rolling Hash to find chunk boundaries based on content.
- **Fixed Chunking:** Insert 1 byte at start -> All 4MB boundaries shift -> All chunks change. (Bad for Dedup).
- **Content Defined Chunking:** Insert 1 byte -> Only the first chunk changes. Boundary remains at "stable" bit pattern.

## Conflict Resolution

**Scenario:**
- User A (Offline) edits `foo.txt`.
- User B (Online) edits `foo.txt`.
- User A comes Online.

**Strategy:**
1. Server check: `CurrentVersion` vs `BaseVersion` of User A.
2. If `Current > Base`, conflict detected.
3. Server creates `foo (Conflicted Copy).txt`.
4. Leaves manual resolution to user.
(Automatic Git-style merge is too risky for binary files like Excel).

## Garbage Collection (Orphaned Blocks)

When a file is deleted/overwritten:
1. `file_versions` entry deleted (Soft delete).
2. Decrement `ref_count` in `blocks` table.
3. If `ref_count == 0`, move to "GC Queue".
4. Async worker deletes blob from S3 (7 days later, to allow undelete).

## Output Checklist

✔ **Schema:** Object/Version/Block table relationship  
✔ **Chunking:** Rabin Fingerprinting (Content Defined Chunking) explanation  
✔ **Conflicts:** Conflicted Copy strategy  
✔ **GC:** Ref counting for block deletion
