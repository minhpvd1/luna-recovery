---
name: sql-patterns
description: SQL query patterns and optimization. Use when writing or optimizing SQL. Triggers on SQL, query, database, join, index, optimize, PostgreSQL, MySQL, SQLite.
---

# SQL Patterns

## Query Patterns
- CTE over subqueries (readability)
- Window functions for analytics
- EXISTS over IN for large sets
- LIMIT for pagination

## Index Strategy
- Index WHERE/JOIN columns
- Composite index order matters
- Don't over-index (write overhead)
- Use EXPLAIN ANALYZE

## Safety
- Parameterized queries (no SQL injection)
- Transactions for multi-statement
- BACKUP before migrations
- Test on production copy

## Common Queries
```sql
-- Pagination
SELECT * FROM t ORDER BY id LIMIT 20 OFFSET 40;

-- Running total
SELECT *, SUM(amount) OVER (ORDER BY date) FROM t;
```