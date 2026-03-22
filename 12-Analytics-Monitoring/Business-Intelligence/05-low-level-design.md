# Step 5 → Deep Dive Low Level Design (LLD)

## Goal
Implementation details for Semantic Layer and Caching

## 1. The Semantic Layer / Query Translation

**Problem:** User drags "Sales". Database has `fact_sales_2023`, `fact_sales_2024`.
**Solution:** Metadata mapping.
- **Logical Model:** `Field: Sales` maps to `SQL: COALESCE(t1.amt, t2.amt)`.
- **Joins:** Engine knows `Customer` joins `Orders` on `cust_id`.
- **Generation:** Construct AST (Abstract Syntax Tree) -> Transpile to `Postgres Dialect` or `T-SQL`.

## 2. Row Level Security (RLS) Injection

**Scenario:** User `Bob` (Region: North) runs a query.
**Naive:** Run full query, filter in App. **Bad**. Moves too much data.
**Smart:** Injection.
- Original: `SELECT sum(amt) FROM sales`.
- Modified: `SELECT sum(amt) FROM sales WHERE region = 'North'`.
- **Implementation:** App Server injects the `WHERE` clause into the AST before SQL generation.

## 3. Caching Strategy (Fingerprinting)

**Cache Key:** `Hash(Query_AST, User_Permissions, Data_Version)`.
- **Query_AST:** The structure of the request.
- **User_Permissions:** If Bob and Alice have different RLS, they CANNOT share cache. `Key = Hash(Query + UserID)`? No, `Hash(Query + RLS_Roles)`.
- **Data_Version:** If ETL runs, invalidate cache.

## 4. Large Result Handling

**Problem:** Query returns 1M rows. Browser crashes.
**Solution:**
- **Server-side Aggregation:** Always encourage `GROUP BY`.
- **Pagination:** Return first 100 rows.
- **Binning:** For Scatter plots, bin data into hexagonal grids on server. Send grid counts, not points.

## Output Checklist

✔ **Compiler:** AST transformation for SQL generation  
✔ **Security:** RLS injection into AST  
✔ **Caching:** Complex Key generation (Roles + Data Freshness)  
✔ **Rendering:** Server-side reduction techniques (Binning)
