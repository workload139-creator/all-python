# MySQL Master — Beginner to Advanced

MySQL is a relational database management system. Learn SQL concepts first, then MySQL-specific administration and features.

## Level 1 — Setup and first database
- Install MySQL Community Server and a client such as MySQL Workbench.
- Understand server, client, database, schema and connection settings.
- Connect locally; create a database and table.
- MySQL data types: INT, DECIMAL, VARCHAR, TEXT, DATE, DATETIME, TIMESTAMP and JSON.
- Import/export CSV using safe, controlled workflows.

## Level 2 — MySQL SQL
- SELECT, WHERE, ORDER BY, LIMIT, GROUP BY, HAVING.
- INSERT, UPDATE, DELETE.
- INNER/LEFT/RIGHT JOIN, subqueries, UNION and CTEs (version support matters).
- Functions for strings, dates, numeric values and NULL handling.
- Views, stored procedures, functions and triggers: purpose and maintenance trade-offs.

## Level 3 — Schema design and integrity
- Primary and foreign keys; InnoDB storage engine.
- Constraints and referential actions.
- Normalization and ER diagrams.
- Transactions, COMMIT, ROLLBACK and ACID.
- Character sets and collations; utf8mb4 concepts.

## Level 4 — Administration and security
- Create users and grant only required privileges.
- Authentication and password hygiene.
- Server configuration basics and connection limits.
- Backups and restore drills; logical vs physical backup concepts.
- Logs, monitoring and safe upgrades.
- Do not expose database ports publicly without a carefully designed secure architecture.

## Level 5 — Performance
- Indexes, composite indexes and index trade-offs.
- EXPLAIN and query-plan reading.
- InnoDB basics, buffer pool concepts and transaction locking.
- Slow query log and query optimization.
- Pagination and avoiding unnecessary SELECT-all queries in production workloads.

## Tools
- MySQL Community Server.
- MySQL Workbench.
- mysql command-line client.
- mysqldump for logical backups (review options and test restores).
- EXPLAIN for query plans.

## Projects
1. Student registration database.
2. Inventory and stock tracking.
3. Online shop orders and payments ledger (use fake sample data).
4. Reporting database with views, indexes and tested backup/restore.

**Mastery check:** create a relational schema, manage users securely, write multi-table queries, interpret EXPLAIN, and complete a tested backup/restore.
