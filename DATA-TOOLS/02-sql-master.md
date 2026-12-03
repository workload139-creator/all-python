# SQL Master — Beginner to Advanced

SQL (Structured Query Language) is used to define, query and manage relational data. SQL is a language; MySQL and PostgreSQL are database systems.

## Level 1 — Database foundations
- Data, tables, rows, columns, schema and relational model.
- Primary key, foreign key, candidate key and constraints.
- NULL vs zero vs empty string.
- Data types: integer, decimal, text, date/time and boolean concepts.
- Entity relationship diagrams and normalization basics (1NF, 2NF, 3NF).

## Level 2 — Querying data (SELECT)
- SELECT, FROM, DISTINCT, aliases.
- WHERE, AND, OR, NOT, IN, BETWEEN, LIKE, IS NULL.
- ORDER BY, LIMIT/FETCH (syntax varies by database).
- Expressions, CASE, COALESCE and NULL handling.
- Aggregate functions: COUNT, SUM, AVG, MIN, MAX.
- GROUP BY and HAVING.

## Level 3 — Combining data
- INNER, LEFT, RIGHT and FULL OUTER JOIN (support varies).
- Self joins and cross joins.
- UNION and UNION ALL.
- Subqueries: scalar, correlated and EXISTS.
- Common Table Expressions (WITH).
- Set operations and duplicate handling.

## Level 4 — Advanced querying
- Window functions: ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD.
- OVER, PARTITION BY and window frames.
- Conditional aggregation.
- Date/time and string functions (database-specific details).
- Views and materialized views (support differs).
- Recursive CTE concepts.

## Level 5 — Data definition and changes
- CREATE, ALTER, DROP; tables and schemas.
- INSERT, UPDATE, DELETE.
- Constraints: NOT NULL, UNIQUE, CHECK, PRIMARY KEY, FOREIGN KEY.
- Transactions: BEGIN, COMMIT, ROLLBACK.
- ACID properties and isolation-level concepts.
- Safe changes: preview with SELECT, use transactions where supported, back up important data.

## Level 6 — Design, performance and security
- ER diagrams, normalization and deliberate denormalization.
- Indexes: B-tree concepts, composite indexes and selectivity.
- Query plans and EXPLAIN; identify expensive scans/joins.
- Parameterized queries and SQL injection prevention.
- Roles, least privilege, backups, restore testing and audit logs.
- Pagination, constraints and data integrity.

## Practice schema
Create students, courses, enrollments and marks tables. Add primary/foreign keys, insert sample data, then write queries for student-wise courses, average marks, top scores, students with no enrollment and course-wise counts.

## Projects
1. Student management database.
2. Library database with books, members, loans and overdue reports.
3. Shop orders database with customers, products, orders and order items.
4. Sales analysis using joins, CTEs and window functions.

**Mastery check:** design a normalized schema, write joins and analytical queries, explain NULL behavior and transactions, and use EXPLAIN to investigate a slow query.
