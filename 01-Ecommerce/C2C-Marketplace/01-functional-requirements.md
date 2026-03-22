# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a C2C Marketplace (like eBay, OLX, Craigslist, Facebook Marketplace)

## Core Use Cases

### User Management
- Unified account (User can be both Buyer and Seller)
- User reputation and trust score
- Identity verification (phone, email, social)
- Location-based profile

### Listing Management (Seller Side)
- Post item for sale (photos, description, price)
- Location tagging (Geohash)
- Category selection
- Promote/Boost listing (monetization)
- Mark as sold / Deactivate

### Discovery & Search (Buyer Side)
- Location-based search ("Items near me")
- Category browsing
- Advanced filters (price, condition, distance)
- Saved searches & alerts

### Communication & Negotiation
- In-app chat (crucial for C2C)
- Make an offer / Counter-offer
- Schedule meetup (location sharing)
- Privacy masking (hide phone numbers)

### Transaction & Safety
- Secure payments (Escrow service)
- Shipping integration (label generation)
- Dispute resolution
- Fraud detection (scam prevention)
- Rating & Review system

## Core Features (MVP)

✅ User registration & profiles  
✅ Post ad with photos  
✅ Geo-search & feed  
✅ In-app chat  
✅ Basic moderation  
✅ Favorites/Watchlist  

## Optional Features (Nice-to-Have)

⭐ Escrow payments  
⭐ Shipping integration  
⭐ Video listings  
⭐ Auction mechanics  
⭐ AI price suggestion  
⭐ Community groups  
⭐ Live streaming sales  

## Scope Boundaries

### In Scope
- Mobile-first C2C platform
- Hyper-local discovery
- Real-time chat
- User trust system
- Basic payment integration

### Out of Scope
- Inventory management (users hold their own stock)
- Warehousing/Fulfillment (users handle shipping)
- B2C features (bulk uploads, store management)
- Cross-border trade (focus on local first)

## Example Clarification Questions

**Q1:** Is it local (OLX) or shipping-based (eBay)?  
**A:** Hybrid - Support both local meetups and shipping with escrow.

**Q2:** How do we handle payments?  
**A:** Escrow model - Hold funds until buyer confirms receipt.

**Q3:** What about trust & safety?  
**A:** Critical. Need identity verification, chat monitoring, and scam detection.

**Q4:** Usage pattern?  
**A:** High read/search, moderate write (posts), high chat volume.

**Q5:** Listing lifespan?  
**A:** Listings expire after 30 days if not renewed.

## User Workflows

### Workflow 1: Post an Item
```
User → Take Photos → Add Details → Set Location → 
Post → Moderation Check → Live on Feed
```

### Workflow 2: Buy Item (Local)
```
Buyer → Search "Near Me" → Chat with Seller → 
Negotiate Price → Agree on Meetup → 
Meet & Pay → Mark Sold → Rate Seller
```

### Workflow 3: Buy Item (Shipping)
```
Buyer → "Buy Now" → Pay to Escrow → 
Seller gets Label → Ships Item → 
Buyer Receives → Funds Released → Rate Seller
```

## Key Differences from B2C/B2B

| Aspect | C2C (OLX/eBay) | B2C (Amazon) |
|--------|----------------|--------------|
| **Inventory** | Unique, unstandardized items | Standardized SKUs |
| **User Role** | Prosumer (Buy & Sell) | Distinct Buyer/Seller |
| **Discovery** | Location/Recency based | Relevance/Catalog based |
| **Trust** | Low (needs verification) | High (Brand trust) |
| **Communication** | High touch (Chat) | Low touch (Automated) |
| **Pricing** | Negotiable | Fixed |
| **Content** | User Generated (Lower quality) | Studio Quality |

## Output Checklist

✔ **Feature List:** Defined  
✔ **Scope:** Local + Shipping hybrid  
✔ **Workflows:** Documented  
✔ **C2C Specifics:** Trust, Chat, Location  
✔ **Clarification Questions:** Answered
