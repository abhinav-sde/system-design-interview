# Step 6 → Discuss Tradeoffs

## Goal
Architectural decisions & alternatives for BI

## 1. Data Access: Live vs Extract

### Option A: Live Connection
**Pros:** Real-time. No data duplication.
**Cons:** Slow dashboard if DB is slow. Loads DB.
**Verdict:** Use for "Operational Dashboards".

### Option B: Extract (In-Memory)
**Pros:** Blazing fast interaction. Offline access.
**Cons:** Stale data (Daily refresh).
**Verdict:** Use for "Strategic Analysis" (Year-over-Year trends).

## 2. Calculation: Database vs BI Tool

### Option A: Pushdown (DB does work)
**Pros:** DB is powerful. Minimizes network transfer.
**Cons:** Vendor lock-in (SQL dialects).

### Option B: Pull (BI tool does work)
**Pros:** Consistent functions (`date_parse` works same everywhere).
**Cons:** Moving raw data is slow.
**Verdict:** **Pushdown** as much as possible. Only do final formatting in BI tool.

## 3. Visualization: Server vs Client

### Option A: Server Side Rendering (Image)
**Pros:** Consistent. Works on thin clients.
**Cons:** Non-interactive (Can't hover). Bandwidth (Images are heavy).

### Option B: Client Side (Canvas/D3) - (Chosen)
**Pros:** Interactive.
**Cons:** Heavy JS.
**Verdict:** Client Side for Web UI. Server Side for Email Reports.

## Output Checklist

✔ **Access:** Live vs Extract use cases  
✔ **Compute:** Pushdown (Push logic to data) philosophy  
✔ **Rendering:** Hybrid approach (Client for Web, Server for Email)  
✔ **Tradeoff:** Freshness vs Performance
