# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Playlist Management and Gapless Playback

## Playlist Schema (Cassandra)

Playlists are immutable lists of revisions (Git-like) to handle sync conflicts.

```cql
-- Metadata about the playlist
CREATE TABLE playlists (
    playlist_id UUID PRIMARY KEY,
    owner_id UUID,
    name TEXT,
    snapshot_id UUID, -- Head revision
    is_public BOOLEAN
);

-- The actual tracks
CREATE TABLE playlist_tracks (
    playlist_id UUID,
    position INT,
    track_id UUID,
    added_by UUID,
    added_at TIMESTAMP,
    PRIMARY KEY (playlist_id, position)
);
```

**Conflict Resolution:**
User A deletes Song 1. User B adds Song 2.
- Server accepts both if `snapshot_id` matches.
- If distinct, Last Write Wins (LWW) or operational transform (OT) logic.

## Gapless Playback Implementation

**Problem:** MP3/AAC files have "padding" (silence) at start/end due to encoding blocks.
**Solution:**
1. **Metadata:** Store `padding_start_ms` and `padding_end_ms` in DB.
2. **Client Config:** 
   - Decoder reads metadata.
   - Skips exactly $N$ samples at start.
   - Stops exactly $M$ samples early.
3. **Pre-loading:**
   - Two Audio Decoders active in RAM.
   - **Player A:** Playing Current Song.
   - **Player B:** Buffering Next Song.
   - **Transition:** Cross-fade A->B or instant switch.

## Recommendation System (Collaborative Filtering)

**Matrix Factorization (ALS):**
User-Item Matrix is sparse.
Decompose into `UserVectors` and `SongVectors`.

```python
# Spark Job (Pseudo)
model = ALS.train(ratings, rank=10, checkPointInterval=2)
user_vectors = model.userFeatures()
song_vectors = model.productFeatures()

# Nearest Neighbor
similar_songs = CosineSimilarity(song_vectors, song_vectors)
```

**Annoy (Approximate Nearest Neighbors Oh Yeah) - Spotify Library:**
- Build trees to search vectors fast.
- Find "Songs near user vector" in $O(\log N)$.

## Audio File Structure (Ogg Vorbis)

Structure of a stream on CDN:
`[Header | Page 1 | Page 2 | ... | Page N]`

- **Encrypted:** Only the *body* of pages is encrypted (AES-CTR).
- **Header:** Cleartext (Contains seek table).
- **Seeking:** Client requests Byte Range `Range: bytes=1000-2000`.

## Output Checklist

✔ **Schema:** Cassandra table for playlist tracks  
✔ **Audio:** Gapless playback logic (Sample skipping)  
✔ **ML:** ALS Matrix Factorization & Annoy library  
✔ **Sync:** Snapshot-based revision control
