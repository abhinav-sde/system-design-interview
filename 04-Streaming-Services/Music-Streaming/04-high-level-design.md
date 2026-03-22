# Step 4 → High Level Design (HLD)

## Goal
System architecture for Music Platform

## Architecture Diagram

```
       ┌───────────────────────────────┐
       │     Client (Mobile/Web)       │
       └──────────────▲────────────────┘
                      │
       ┌──────────────▼────────────────┐
       │         CDN (Audio)           │ ◄── Encrypted Files
       └──────────────▲────────────────┘
                      │
           ┌──────────┴──────────┐
           │     API Gateway     │
           │ (Traffic Director)  │
           └──────────┬──────────┘
                      │
    ┌─────────────────┼────────────────────────┐
    │                 │                        │
┌───▼───┐         ┌───▼───┐               ┌────▼─────┐
│Search │         │User   │               │Player    │
│Svc    │         │Library│               │Svc       │
└───┬───┘         └───┬───┘               └────┬─────┘
    │                 │                        │
┌───▼───┐         ┌───▼───┐               ┌────▼─────┐
│Elastic│         │Cass-  │               │Metadata  │
│Search │         │ andra │               │DB (SQL)  │
└───────┘         └───┬───┘               └────┬─────┘
                      │                        │
             ┌────────▼─────────┐      ┌───────▼──────┐
             │ Playlist Svc     │      │   Royalty    │
             │ (Active/Hot)     │      │   Ledger     │
             └────────┬─────────┘      └──────────────┘
                      │
                ┌─────▼──────┐
                │Audio Store │ (S3)
                └────────────┘
```

## Component Breakdown

### 1. Player Service
- Handles "Next Song" logic.
- **Context Aware:** Needs to know if playing from "Album", "Playlist", or "Radio".
- **DRM:** Issues licenses.

### 2. User Library & Playlist Service
- **Storage:** Cassandra (Wide Column).
- **Schema:** Partition Key = `PlaylistID`.
- **Reason:** Users append to playlists frequently. Read whole list frequently.
- **Versioning:** Playlists have `snapshot_id` to sync changes across devices.

### 3. Search Service
- **Tech:** Elasticsearch.
- **Difficulty:** Fuzzy match. "Bohemin Rapcity" -> "Bohemian Rhapsody".
- **Ranking:** Boost popular tracks.

### 4. Royalty Ledger (Accounting)
- **Input:** Kafka stream of `StreamEnd` events.
- **Logic:**
  - If `duration > 30s` -> Count as Stream.
  - Aggregation: Sum streams per Artist per Region per Month.
- **Importance:** Financial accuracy.

## Data Flows

### Flow: Client Start-up (Sync)
1. App opens.
2. Calls `GET /playlist/updates?since=ver_100`.
3. **Playlist Svc** checks diffs.
4. Returns: "Added Song X to Gym Playlist".
5. Local DB updated.

### Flow: Playing Music
1. User clicks Play on "Top 50".
2. App gets list of Track IDs.
3. App resolves Track IDs -> CDN URLs.
4. App downloads **First 3 songs** (Current + 2 Next).
5. Begins decryption & playback.
6. After 30s, App sends `POST /track-end` (Analytics).

### Flow: P2P (Deprecated but interesting)
*Note:* early Spotify used P2P to save bandwidth. Now uses CDN.
*Modern:* Device Cache is the new "P2P".

## Output Checklist

✔ **Architecture:** Separation of Playlist (Cassandra) and Metadata (SQL)  
✔ **Caching:** Client-side pre-fetching (Next 2 songs)  
✔ **Financials:** Royalty Ledger component  
✔ **Search:** Fuzzy matching requirement
