# PostgreSQL Master — Beginner to Advanced

PostgreSQL is an open-source relational database system with strong SQL support and advanced features. Learn portable SQL first, then PostgreSQL-specific features.

## Level 1 — Installation and basics
- Install PostgreSQL locally; use psql and optionally pgAdmin.
- Server, cluster, database, schema, role and connection concepts.
- CREATE DATABASE, CREATE SCHEMA, CREATE TABLE.
- Data types: integer, numeric, text, boolean, date, timestamp, UUID, arrays and JSON/JSONB.
- psql basics: connect, list databases/tables, describe objects and run scripts.

## Level 2 — Querying and data integrity
- SELECT, filters, sorting, grouping and aggregates.
- Joins, subqueries, CTEs and window functions.
- INSERT, UPDATE, DELETE and RETURNING.
- Primary/foreign keys, UNIQUE, CHECK, NOT NULL and exclusion constraint concepts.
- Transactions and isolation levels.
- Views and materialized views.

## Level 3 — PostgreSQL features
- SERIAL/identity columns and sequences.
- JSON and JSONB operators/indexing concepts.
- Arrays, range types and full-text search overview.
- UPSERT with INSERT ... ON CONFLICT.
- Functions, procedures and triggers.
- Extensions: understand trust, compatibility and maintenance before enabling.

## Level 4 — Administration and security
- Roles, memberships and GRANT/REVOKE.
- Authentication configuration and pg_hba.conf concepts.
- Least privilege, TLS connections and secrets management.
- Backup/restore with pg_dump and pg_restore; test recovery.
- WAL, checkpoints, vacuum and autovacuum concepts.
- Logs, monitoring and safe version upgrades.

## Level 5 — Performance and operations
- B-tree and other index types; composite and partial indexes.
- EXPLAIN and EXPLAIN ANALYZE; use carefully on production workloads.
- Query planning, statistics and ANALYZE.
- Connection pooling concepts.
- Replication, high availability and point-in-time recovery concepts.
- Partitioning and large-table maintenance.

## Tools
- PostgreSQL Server and psql.
- pgAdmin.
- pg_dump / pg_restore.
- EXPLAIN / EXPLAIN ANALYZE.
- Optional: a database client such as DBeaver.

## Projects
1. Library system with members, books and loans.
2. Booking database with conflict-prevention constraints.
3. JSONB product catalog and search.
4. Reporting database with CTEs, window functions and indexes.
5. Backup/restore and role-permission demonstration.

**Mastery check:** design a reliable schema, use transactions and constraints, manage roles, query JSONB, read query plans and demonstrate a successful restore.
