# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Hotel Booking Platform (like Airbnb, Booking.com, Marriott)

## Core Use Cases

### Guest Facing
- **Search:** Find hotels by City, Date Range, and Guests.
- **View Details:** Photos, Amenities, Reviews.
- **Book:** Reserve a room (Pay Deposit).
- **Manage:** Cancel or Modify booking.

### Host/Hotel Facing
- **Inventory:** Manage Rooms and Availability (Calendar).
- **Pricing:** Set Nightly Rates.
- **Confirmation:** Receive Booking notifications.

### System Facing
- **Overbooking Check:** Eliminate double-bookings.
- **Payment Processing:** Handle authorizations/refunds.
- **Notifications:** Email/SMS confirmations.

## Core Features (MVP)

✅ Search Engine (Geo + Date Availability)  
✅ Booking Engine (Transactional)  
✅ Inventory Management (Calendar)  
✅ Payment Gateway Integration  
✅ Review System  

## Optional Features (Nice-to-Have)

⭐ Dynamic Pricing (Surge pricing during holidays)  
⭐ Recommendation System ("You might like...")  
⭐ Channel Manager (Sync with Expedia/Agoda)  
⭐ Loyalty Points  

## Scope Boundaries

### In Scope
- The core booking flow.
- Handling race conditions (Two users booking same room).

### Out of Scope
- Flight booking (Different logic).
- Hotel Backend (Housekeeping management systems).

## Example Clarification Questions

**Q1:** Latency for Search?  
**A:** < 500ms. Searching must be fast.

**Q2:** Consistency?  
**A:** **Strong**. Double bookings are the worst UX. If search shows "Available", booking *might* fail if someone else grabbed it, but once Booked, it is guaranteed.

**Q3:** Hierarchy?  
**A:** Hotel -> Room Type (PRO) -> Inventory Count (5 Rooms). OR Individual listings (Airbnb style). We will design for **Hotel/RoomType** scale (Harder).

**Q4:** Scale?  
**A:** 1 Million Hotels. 100 Million Users.

## User Workflows

### Workflow 1: Search
```
User Search: "Paris", "Aug 1 - Aug 5".
System finds Hotels in Paris.
Filter: Check valid inventory for [Aug1, Aug2, Aug3, Aug4].
Return List.
```

### Workflow 2: Booking
```
User clicks "Book Room".
System locks inventory for 10 mins.
User pays.
System confirms booking.
Inventory permanently deducted.
```

## Key Challenges specific to Booking
1.  **Date Range Queries:** "Is Room 101 free on Aug 1, 2, 3, AND 4?".
2.  **Concurrency:** High demand events (Concerts) cause race conditions.
3.  **Search Indexing:** Pricing changes frequently, Index must be fresh.

## Output Checklist

✔ **Consistency:** Strong booking guarantees  
✔ **Search:** Date-range availability logic  
✔ **Inventory:** Room Type vs Individual Unit distinction  
✔ **Scale:** 1M Hotels support
