# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Global Leaderboard System (Gaming, Sales, Fitness)

## Core Use Cases

### User Facing
- **Submit Score:** Player finishes level, updates score (+50 points).
- **View Rank:** "I am ranked #10,502".
- **View Top N:** "Show Top 100 Players".
- **View Relative:** "Show 5 players above and below me".

### System Facing
- **Real-time:** Updates reflected immediately.
- **Reset:** Weekly/Monthly seasons.
- **Partitions:** Country-specific or Clan-specific leaderboards.

## Core Features (MVP)

✅ Score Ingestion API  
✅ Ranking Engine (Sorted Set)  
✅ Query API (Top K, Around Me)  
✅ Seasonal Resets  

## Optional Features (Nice-to-Have)

⭐ Historical Ranks (Season 1 vs Season 2)  
⭐ Cheater Removal (Ban user -> Remove score)  
⭐ Percentiles ("Top 1%")  

## Scope Boundaries

### In Scope
- High throughput writes.
- Efficient sorting of Millions of entries.

### Out of Scope
- Storing game Replays (Just the score).

## Example Clarification Questions

**Q1:** Scale?  
**A:** 10 Million Daily Active Users (DAU). All playing at once.

**Q2:** Update Rate?  
**A:** After every match. 50k updates/sec peak.

**Q3:** Accuracy?  
**A:** Absolute precision. No "approximate" ranks for Top 1000. Real-time.

**Q4:** Score Type?  
**A:** Integer points. Tie-breaking required (Time achieved).

## User Workflows

### Workflow 1: Score Update
```
Player finishes game. Score: 5000.
API receives `POST /score { used_id: A, score: 5000 }`.
Service updates Rank.
Service returns: "New Rank: #42".
```

### Workflow 2: View Leaderboard
```
UI requests "Top 50".
Service returns list `[ {User: X, Score: 9999}, ... ]`.
UI requests "My Rank".
Service returns `User: A, Rank: #4200`.
```

## Key Challenges specific to Leaderboards
1.  **Sorting Cost:** Sorting 10M items on every insert is O(N log N). Too slow for SQL.
2.  **Concurrency:** 50k updates/sec on the same list.
3.  **Hotspots:** Reading "Top 10" while writing "Top 10".

## Output Checklist

✔ **Query Types:** Top K, Around Me, Absolute Rank  
✔ **Latency:** Real-time requirement  
✔ **Volume:** 10M items Sorting challenge  
✔ **Seasonality:** Periodic reset requirement
