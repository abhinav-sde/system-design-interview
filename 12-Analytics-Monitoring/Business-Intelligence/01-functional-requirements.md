# Step 1 → Clarify Functional Requirements

## Goal
Understand what to build for a Business Intelligence (BI) Platform (like Tableau, PowerBI, Looker)

## Core Use Cases

### User Facing (Business User)
- **Connect Data:** Import CSV, Connect to Postgres/Snowflake.
- **Model:** define relationships (Orders -> Customers).
- **Visualize:** Drag-and-drop charts (Bar, Pie, Map).
- **Dashboard:** Composing multiple charts.
- **Share:** Email Scheduled PDF reports.

### System Facing
- **Refresh:** Scheduled extract refresh (Every night at 1 AM).
- **Direct Query:** Live SQL against database.
- **Caching:** Speed up repeated rendering.

## Core Features (MVP)

✅ Data Connector Layer (JDBC/ODBC)  
✅ Semantic Layer (SQL Generator)  
✅ Visualization Engine  
✅ Report Scheduler  
✅ Access Control (Row Level Security)  

## Optional Features (Nice-to-Have)

⭐ NLP Query ("Show me sales by region")  
⭐ Collaborative Editing  
⭐ Data Alerting ("Email if Sales < Target")  

## Scope Boundaries

### In Scope
- The "Presentation Layer" and "Query Generation".
- Caching results.

### Out of Scope
- The Data Warehouse itself (We assume Snowflake/Redshift exists). We are building the Tool that sits ON TOP of it.

## Example Clarification Questions

**Q1:** Latency?  
**A:** Interactive Dashboards < 5s. Complex Reports can take minutes (Async).

**Q2:** Data Volume?  
**A:** Connecting to Warehouses with Petabytes. The BI tool downloads result sets (MBs/GBs).

**Q3:** Security?  
**A:** Critical. "Sales Rep North" should ONLY see North sales. (Row Level Security).

**Q4:** Usage?  
**A:** 10,000 Employees viewing Daily Reports.

## User Workflows

### Workflow 1: Create Report
```
Data Analyst connects to 'Snowflake'.
Selects Tables: 'Fact_Sales', 'Dim_Date', 'Dim_Product'.
Joins them.
Drops 'Revenue' on Y-Axis, 'Date' on X-Axis.
System generates SQL: `SELECT Date, SUM(Revenue) ...`.
Executes.
Renders Chart.
```

### Workflow 2: View Report
```
CEO opens "Daily Revenue".
System checks Cache.
If stale, Executes Query.
Returns JSON.
Browser renders Graphics.
```

## Key Challenges specific to BI
1.  **SQL Generation:** Translating Drag-and-Drop to optimized SQL for different dialects (Postgres vs BigQuery).
2.  **Concurrency:** 1000 users refreshing dashboard at 9 AM kills the Database.
3.  **Visualization:** Rendering 100k points in browser (WebGL).

## Output Checklist

✔ **Role:** Semantic Layer defining relationships  
✔ **Performance:** Caching necessity for concurrency  
✔ **Security:** Row Level Security (RLS) requirement  
✔ **Execution:** Direct Query vs Extract modes
