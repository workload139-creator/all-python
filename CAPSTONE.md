# Capstone — Ship your own application

Choose a useful problem: student records, inventory, finance tracker, tournament manager, booking or learning tracker.

## Deliverables
1. Problem statement and user stories.
2. Architecture diagram and folder structure.
3. Database schema and migrations.
4. API contract and input validation.
5. Authentication and server-side authorization where needed.
6. Unit and integration tests.
7. Logging, configuration and secret management.
8. Deployment guide and health endpoint.
9. Backup/restore notes.
10. README with screenshots, setup and limitations.

Suggested layout:
```text
app/
  api/          # routes and schemas
  services/     # business rules
  repositories/ # database access
  models/       # persistence models
  core/         # settings/security
tests/
migrations/
README.md
```

Keep design as simple as requirements allow. A capstone is done when another developer can install it and verify behavior, not merely when a home page looks attractive.

## Review
Can another person run it? Are secrets absent from Git? Are edge cases tested? Can users access another user's data? Are schema changes reproducible? Can data be backed up/restored? Are limitations documented?
