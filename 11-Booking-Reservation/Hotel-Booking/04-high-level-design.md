# Step 4 → High Level Design (HLD)

## Goal
System architecture for OTA

## Architecture Diagram

```
       ┌───────────────┐
       │ User (Web/App)│
       └───────▲───────┘
               │
      ┌────────▼─────────┐
      │ API Gateway      │
      └────────┬─────────┘
               │
      ┌────────┴───────────────────┐
      ▼                            ▼
┌──────────────┐          ┌────────────────┐
│ Service Svc  │          │ Booking Svc    │
│ (Search)     │          │ (Transactional)│
└─────┬────────┘          └───────┬────────┘
      │                           │
┌─────▼────────┐          ┌───────▼────────┐
│ ElasticSearch│          │ Booking DB     │
│ (Geo/Text)   │          │ (Relational)   │
└──────────────┘          └───────┬────────┘
                                  │
                          ┌───────▼────────┐
                          │ Inventory DB   │
                          │ (Availability) │
                          └────────────────┘
```

## Component Breakdown

### 1. Booking Service (The Core)
- **Role:** Handles Reservation logic.
- **Database:** Relational (Postgres).
- **Locking:** Handles concurrency control.

### 2. Search Service (The View)
- **Role:** Fast queries.
- **Database:** Elasticsearch / Solr.
- **Data:** Denormalized view of `Hotel + aggregated availability`.

### 3. Inventory Service/DB
- **Role:** Truth source for "Is Room X free on Date Y?".
- **Structure:** `RoomTypeID -> Date -> Count`.

### 4. CDC (Change Data Capture)
- **Role:** Debezium / Kafka.
- **Flow:** Inventory DB Update -> Kafka -> Search Indexer -> Elasticsearch.
- **Goal:** Keep Search results fresh (~1s lag).

## Data Flows

### Flow: Search "Paris, Aug 1-3"
1. Search Svc queries ES: `City=Paris AND Available_Dates includes [Aug1, Aug2]`.
2. Returns list of Hotels + Prices.

### Flow: Booking
1. User clicks "Book".
2. Booking Svc starts Transaction.
3. Checks Inventory: `Count > 0` for all requested dates.
4. Decrements Inventory: `Count = Count - 1`.
5. Creates `Reservation` record (Status: PENDING_PAYMENT).
6. Commit.
7. Redirects to Payment Gateway.

## Output Checklist

✔ **Architecture:** Separation of Search (ES) vs Booking (SQL)  
✔ **Sync:** CDC pipeline for keeping Search fresh  
✔ **Data:** Normalized Inventory DB vs Denormalized Search Index  
✔ **Service:** Role of Inventory Service as truth source
