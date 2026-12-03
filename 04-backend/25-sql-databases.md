# 25 — SQL and databases

Learn relational tables, rows, primary/foreign keys, constraints, indexes, transactions and migrations.

```sql
CREATE TABLE tasks (
  id INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  is_done BOOLEAN NOT NULL DEFAULT FALSE
);
INSERT INTO tasks (id, title) VALUES (1, 'Learn SQL');
SELECT id, title FROM tasks WHERE is_done = FALSE;
UPDATE tasks SET is_done = TRUE WHERE id = 1;
```

Start Python database work with sqlite3. Always parameterize:

```python
cursor.execute("SELECT * FROM tasks WHERE id = ?", (task_id,))
```

Never concatenate user input into SQL. Learn PostgreSQL and SQLAlchemy after SQL fundamentals.

**Practice:** users/tasks schema; filter/sort/count queries; commit/rollback; explain index trade-offs.

**Mini project:** database-backed task manager with migrations.
