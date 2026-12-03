# 26 — Authentication and deployment

Use dedicated password hashing (Argon2/bcrypt), secure sessions or correctly implemented tokens, HTTPS, server-side authorization on every protected operation, input validation, rate limits and safe error messages.

Deployment checklist:
1. Review/pin dependencies.
2. Configure production server command.
3. Set environment secrets and allowed origins/hosts.
4. Connect database securely.
5. Run migrations in controlled deployment.
6. Test health endpoint and important user flows.
7. Configure backups, logs and rollback plan.

Never copy demo authentication into production without understanding the security model.

**Practice:** protect per-user records; move secrets to environment; write host-specific deployment checklist.

**Mini project:** deploy task API with database, password hashing and user data isolation.
