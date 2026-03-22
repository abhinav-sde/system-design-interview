# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for an Event Ticketing System (like Ticketmaster, BookMyShow, Eventbrite)

## Core Use Cases

### User Facing
- **Discovery:** Browser Concerts, Sports, Movies.
- **Seat Selection:** Interactive Venue Map.
- **Queue:** Waiting room for high-demand events.
- **Purchase:** Checkout within timer (e.g., 5 mins).

### System Facing
- **Inventory:** Managing 50,000 seats for a stadium.
- **Concurrency:** Handling 1 Million users trying to buy 50k seats at 10:00 AM.
- **Access Control:** QR Code generation for entry.

## Core Features (MVP)

✅ Event/Venue Management  
✅ Interactive Seat Map  
✅ Virtual Waiting Room (The Queue)  
✅ Concurrency Locking  
✅ Dynamic QR Code (Anti-scalping)  

## Optional Features (Nice-to-Have)

⭐ Resale Marketplace (Verified Fan)  
⭐ Dynamic Pricing  
⭐ Social Sharing  
⭐ Bundle Offers (Parking + Ticket)  

## Scope Boundaries

### In Scope
- The "On-Sale" spike traffic.
- Selecting specific seats.

### Out of Scope
- Event Logistics (Artist booking).
- Venue Operations (Security guards).

## Example Clarification Questions

**Q1:** Latency?  
**A:** During "On Sale", latency matches are secondary to **Availability**. It's okay if user waits 5 mins in queue. But checkbout must be error-free.

**Q2:** Traffic Pattern?  
**A:** **Extreme Burst**. 0 traffic -> 1M traffic in 1 second. (Taylor Swift Eras Tour scenario).

**Q3:** Consistency?  
**A:** **Highest**. Selling the same seat twice causes a fight at the venue.

**Q4:** Scale?  
**A:** 100,000 Seats. 5 Million Users in queue.

## User Workflows

### Workflow 1: The "On Sale"
```
User visits page at 9:55 AM.
System places User in "Waiting Room".
At 10:00 AM, System randomizes queue order.
User 1 allowed in. Picks 2 Seats.
System Locks Seats (5 min TTL).
User Pays.
System Finalizes.
```

## Key Challenges specific to Ticketing
1.  **Thundering Herd:** 10M requests at 10:00:00.
2.  **Database Locking:** Locking 50k rows individually is chaotic.
3.  **Bot Prevention:** Scalpers using scripts to grab best seats.

## Output Checklist

✔ **Traffic:** Burst profile definition (Thundering Herd)  
✔ **Consistency:** Zero tolerance for double-booking  
✔ **UX:** Virtual Queue necessity  
✔ **Security:** Anti-scalper focus
