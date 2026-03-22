# Step 4 → High Level Design (HLD)

## Goal
System architecture for Reporting Platform

## Architecture Diagram

```
       ┌───────────────┐
       │ Browser (App) │
       └───────▲───────┘
               │ JSON / WebSocket
      ┌────────▼─────────┐
      │ App Server       │ ◄── Metadata / Org Logic
      │ (API Layer)      │
      └────────┬─────────┘
               │
      ┌────────▼─────────┐       ┌───────────────┐
      │ Query Engine     │──────►│ Cache (Redis) │
      │ (Translator)     │       │ (Results)     │
      └────────┬─────────┘       └───────────────┘
               │
      ┌────────┴───────────────────────────┐
      ▼                                    ▼
┌──────────────┐                 ┌────────────────┐
│ Data Connectr│                 │ Extract Engine │
│ (JDBC Pool)  │                 │ (In-Memory DB) │
└─────┬────────┘                 └───────┬────────┘
      │ SQL                              │
┌─────▼────────┐                 ┌───────┴────────┐
│ External DW  │                 │ Local Storage  │
│ (Snowflake)  │                 │ (Files/SSD)    │
└──────────────┘                 └────────────────┘
```

## Component Breakdown

### 1. App Server
- **Role:** Auth, Metadata (This chart belongs to Dashboard X), Permissions.

### 2. Query Engine (The "VizQL")
- **Role:** Translates `(Fields: [Sales, Region], Filters: [Year=2024])` into SQL.
- **Logic:** Smart caching. Checks Redis `Hash(Query)` before executing.

### 3. Data Connectors
- **Role:** Drivers.
- **Management:** Connection Pooling. secure credential storage.

### 4. Extract Engine (Hyper/VertiPaq)
- **Role:** Fast cache.
- **Logic:** Imports data from Slow DW into Local Columnar Format for sub-second interaction.

### 5. Scheduler / Background Worker
- **Role:** "Refresh Extract at 1 AM". "Send PDF at 8 AM".
- **Queue:** RabbitMQ/Redis.

## Data Flows

### Flow: View Dashboard (Live Connection)
1. Browser requests Dashboard.
2. Query Engine generates SQL (`SELECT sum(sales)...`).
3. Connects to Snowflake. Executes.
4. Returns result.
5. Caches Result.

### Flow: Scheduled PDF
1. Scheduler triggers job.
2. Worker mimics a User Session.
3. Renders Dashboard to Headless Chrome.
4. Captures Screenshot/PDF.
5. Emails via SMTP.

## Output Checklist

✔ **Architecture:** Connectivity Layer vs Engine Layer  
✔ **Modes:** Live Query vs Extract Engine path  
✔ **State:** Metadata management for dashboard definitions  
✔ **Output:** PDF/Screenshot worker role
