# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Low-Latency HLS and Chat Optimization

## Low Latency HLS (LL-HLS)

Standard HLS has high latency because you wait for a segment (2-6s) to finish generating.
**LL-HLS** uses two tricks:

### 1. Partial Segments (`.m4s`)
Don't wait 6s. Publish "parts" every 200ms.
- `part.0.m4s` (0.2s)
- `part.1.m4s` (0.4s)
...

**Manifest:**
```text
#EXT-X-PART:URI="part.0.m4s",DURATION=0.2
#EXT-X-PART:URI="part.1.m4s",DURATION=0.2
#EXTINF:2.0,
segment_100.ts
```

### 2. HTTP/2 Push (or Blocked Response)
Client asks: "Give me the NEXT segment when it's ready".
Server holds connection open -> Pushes bytes immediately upon generation.

## Transcoder Worker Logic

```python
class TranscodeWorker:
    def run(self, rtmp_stream):
        # Ffmpeg process
        # Input: RTMP
        # Output: HLS Fragments
        
        cmd = f"ffmpeg -i {rtmp_stream} -c:v libx264 -preset veryfast -f hls -hls_time 2 ..."
        process = subprocess.Popen(cmd)
        
        while True:
            # Monitor health
            if process.cpu_percent() > 90:
                alert("Overloaded")
            
            # Extract ID3 tags for synchronized metadata
            # e.g. "Game event: Goal" injected into stream
            sync_metadata()
```

## Chat Scalability: The "Shedding" Algorithm

When chat moves too fast, we can't show everything.

**Buffer Service:**
```go
// Redis Lua Script
local rate = redis.call('GET', 'chat_rate:channel_123')
if rate > 100 then
   // Drop 90% of messages randomly
   if math.random() > 0.1 then
       return "DROPPED"
   end
end
return "PUBLISHED"
```

**Frontend Rendering:**
Use **Canvas** or **Virtual Scrolling**.
Don't create DOM nodes for every message (Browser crash).
Recycle `<div>` elements.

## Ring Buffer for Replay
Redis List `LPUSH` / `LTRIM`.
- Keep max 100 messages.
- New user fetches `LRANGE 0 100` to see context.

## Output Checklist

✔ **Protocol:** LL-HLS Partial Segments explained  
✔ **Optimization:** Chat Rate Limiting/Shedding logic  
✔ **Frontend:** Virtual Scrolling for perf  
✔ **Transcoder:** FFmpeg wrapper logic
