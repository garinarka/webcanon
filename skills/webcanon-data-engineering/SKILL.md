---
name: webcanon-data-engineering
description: Design or review relational database schemas, constraints, transactions, isolation, indexes, query performance, backups, recovery, and database operations using WebCanon's vendor- and version-aware guidance. Use when a task changes data models, SQL, migrations, persistence, or database reliability.
compatibility: Requires the WebCanon repository checkout in the active workspace; canonical guidance is read from repository-root paths.
metadata:
  webcanon.maturity: experimental
  webcanon.canonical-paths: "databases/, infrastructure/"
---

# WebCanon Data Engineering

## Workflow

1. Identify the application and database scope. Inspect migrations, schema definitions, ORM configuration, connection settings (without exposing secrets), deployment manifests, and lockfiles.
2. Detect the database engine and version from reliable project/runtime evidence. Distinguish a configured driver from the actual production database.
3. Read the applicable canonical guidance:
   - databases/README.md
   - databases/relational/README.md
   - Select databases/postgresql/README.md or databases/mysql/README.md only when the engine matches.
   - Read infrastructure guidance for backup/recovery, PHP-FPM, containerized deployment, or serving topology only when relevant.
4. Define data integrity requirements before choosing tables, keys, relationships, constraints, and indexes. Prefer database-enforced invariants where appropriate.
5. Evaluate transaction boundaries, isolation, concurrency, idempotency, and failure behavior for operations that change persistent state.
6. Inspect query patterns and expected cardinality before recommending indexes or query rewrites. Avoid claiming performance improvements without representative measurement.
7. Treat backup, replication, persistent volumes, and restore testing as distinct concerns. Define recovery objectives and verify restore procedures rather than assuming a backup file is usable.
8. Validate migrations and queries using the project's actual database engine/version and disposable or safely isolated data where possible. Report any environment or test gaps.

## Guardrails

- Do not apply PostgreSQL-specific or MySQL-specific behavior to another engine.
- Do not assume MySQL storage-engine semantics unless the relevant table uses InnoDB.
- Do not treat ORM validation as a replacement for database constraints or transactions.
- Do not recommend indexes without considering write cost, selectivity, query plans, and workload.
- Never expose database credentials or copy secrets into examples, prompts, logs, or commits.
- Do not run destructive migrations, restore operations, or production data changes without explicit approval.
- Do not claim recovery readiness without an observed restore drill and recorded evidence.
