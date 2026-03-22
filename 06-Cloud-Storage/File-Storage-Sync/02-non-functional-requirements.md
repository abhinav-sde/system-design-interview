# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Dropbox-like Service

## Performance Requirements

### Latency
- **Upload:** Limited by User Bandwidth, but start-up overhead must be low.
- **Small File Sync:** < 5s to propagate to other devices.
- **Metadata Ops:** List Folder (`ls`) < 200ms.

### Throughput
- **Heavy Write:** Backups involve massive sequential writes.
- **Heavy Read:** Viral shared links = Thundering herd.

## Scalability

### Storage Volume
- **Capacity:** Exabyte Scale (1000 Petabytes).
- **File Count:** Trillions of objects (Small files are the killer).

### Metadata Scalability
- **Namespace:** Must handle unlimited nesting depth.
- **Sharding:** Cannot simply shard by UserID (Shared folders break this).

## Availability

### Uptime
- **Target:** 99.99% for Core API.
- **Durability:** 99.999999999% (11 9s). NEVER lose user data.
- **Replication:** Multi-region encasures availability even if US-East burns down.

## Reliability

### Data Integrity
- **Checksums:** SHA-256 for every chunk. Verify on upload, storage, and download.
- **Corruption:** Background scrubber (Bit-rot detection).

### Consistency
- **Metadata:** Strong (ACID). If I move a file, it must disappear from old location immediately.
- **Content:** Causal/Eventual.

## Efficiency

### Bandwidth Optimization
- **Dedup:** Save 30-40% storage/bandwidth by detecting duplicates.
- **Compression:** Compress text/docs before encryption.
- **Delta Sync:** Don't re-upload 1GB file for 1KB change.

## Security

### Encryption
- **At Rest:** AES-256 (Server side).
- **In Transit:** TLS 1.3.
- **Encryption Key:** Per-file key (Envelope Encryption).

## Output Checklist

✔ **Durability:** 11 9s requirement (Critical for storage)  
✔ **Integrity:** Checksums everywhere  
✔ **Efficiency:** Delta Sync and Dedup as core NFRs  
✔ **Metadata:** Consistency requirements
