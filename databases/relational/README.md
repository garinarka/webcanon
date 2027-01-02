# Relational Database Foundations

- Status: Proposed
- Maturity: `in-progress` (foundational guidance; advanced modeling and operations pending)
- Scope: Engine-neutral relational data modeling, integrity, transactions, concurrency, and recovery concepts
- Last reviewed: 2027-01-02

## 1. Relational modeling and integrity

Model entities, relationships, keys, and functional dependencies according to domain invariants. Normalize to reduce update anomalies where appropriate; denormalization is a deliberate trade-off that requires consistency and query-cost reasoning.

Prefer database-enforced invariants when they can be represented safely:
- primary keys identify rows and are unique and non-null;
- foreign keys enforce referential integrity;
- unique constraints enforce uniqueness;
- NOT NULL and CHECK constraints restrict permitted values;
- composite keys and constraints may encode multi-column invariants.

Application validation improves feedback and usability, but it cannot prevent every concurrent write or non-application writer from violating an invariant. Database constraints remain the final persistence boundary.

Do not put authorization rules into constraints unless the invariant is genuinely a data-integrity rule. A foreign key proves a referenced row exists; it does not prove the current principal may access it.

## 2. Transactions and ACID

A transaction groups operations into an atomic unit. Understand atomicity, consistency, isolation, and durability in the context of the selected engine and configuration.

Use transactions when multiple changes must commit or roll back together. Keep transactions as short as practical. Avoid holding locks while waiting for user input, remote APIs, or slow external side effects.

A database rollback cannot undo an email, payment request, message already published, or external API call. Use outbox/inbox patterns, idempotency keys, or explicit compensation where distributed workflows require reliable coordination.

## 3. Concurrency and isolation

Isolation levels define which concurrent effects a transaction may observe; names alone do not guarantee identical behavior across engines. Engines differ in MVCC implementation, locking, predicate behavior, gap/next-key locks, and serialization failure handling.

For each critical workflow:
- identify read/write sets and invariants;
- determine whether lost updates, write skew, duplicate creation, or stale reads are possible;
- use constraints, atomic updates, row locks, optimistic concurrency, or stronger isolation as justified;
- handle deadlocks and serialization failures by retrying the complete safe unit of work;
- ensure retries do not repeat non-idempotent external effects.

Never assume that a read followed by a write is atomic merely because both statements execute in one request.

## 4. Indexes and query plans

Indexes trade write/storage overhead for potential read improvements. Select indexes from representative predicates, joins, ordering, cardinality, and measured query plans—not from a rule that every foreign key or column must always have an index.

Use the target engine's explain/analyze facilities carefully. Execution plans depend on statistics, parameter values, data distribution, configuration, and engine version. Benchmark representative workloads and avoid extrapolating from tiny development datasets.

## 5. Access control and secrets

Use least-privilege database accounts. Separate application runtime credentials from migration, backup, monitoring, and administrative identities. Restrict network reachability and require encrypted connections where the deployment threat model requires it.

Do not embed credentials in source control, images, logs, or client-side bundles. Rotate exposed credentials and verify the actual privilege grants rather than assuming a role name is restrictive.

## 6. Backup and recovery

A backup is not proven useful until restoration has been tested. Define recovery point objective (RPO) and recovery time objective (RTO), select backup and log-archiving methods accordingly, protect backup confidentiality/integrity, and test restores in an isolated environment.

Distinguish:
- logical dumps from physical/base backups;
- snapshots from transaction-log/WAL archiving;
- replication from backup;
- backup completion from verified recoverability.

Replication can reproduce accidental deletion or corruption. It is not a substitute for independent, retained backups.

## 7. Engine-specific behavior

Use [PostgreSQL](../postgresql/README.md) and [MySQL](../mysql/README.md) modules for engine-specific defaults, isolation semantics, backup tools, authentication, and operational caveats. Do not transfer a PostgreSQL guarantee or MySQL/InnoDB default to another engine without evidence.

## 8. References

- [SRC-POSTGRESQL-19-DOCS](../../sources/registry.md#src-postgresql-19-docs)
- [SRC-POSTGRESQL-19-TRANSACTIONS](../../sources/registry.md#src-postgresql-19-transactions)
- [SRC-POSTGRESQL-19-ISOLATION](../../sources/registry.md#src-postgresql-19-isolation)
- [SRC-POSTGRESQL-19-CONSTRAINTS](../../sources/registry.md#src-postgresql-19-constraints)
- [SRC-MYSQL-84-INNODB](../../sources/registry.md#src-mysql-84-innodb)
- [SRC-MYSQL-84-ISOLATION](../../sources/registry.md#src-mysql-84-isolation)
- [QA Control Plane](../../quality-assurance/README.md)
