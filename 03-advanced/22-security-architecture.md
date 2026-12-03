# 22 — Security and architecture

Security essentials: validate untrusted input; use parameterized SQL; hash passwords with Argon2/bcrypt through a maintained library; never store plain passwords; keep secrets out of Git/logs; use least-privilege credentials; apply limits/timeouts; update dependencies; return safe public errors.

Separate transport/API, business rules, data access and configuration so core logic can be tested without a web server/database. Avoid unnecessary abstraction.

**Practice:** fix SQL string concatenation; validate API input; create Python .gitignore; diagram HTTP-to-database flow.

**Mini project:** refactor CLI into service/repository layers with unit tests.
