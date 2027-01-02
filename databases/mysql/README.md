# MySQL Database Ecosystem

- Status: Proposed
- Maturity: `in-progress` (LTS engine baseline; deeper administration guidance pending)
- Scope: MySQL 8.4 LTS release track, InnoDB transactions/locking, schema/indexing, privileges, and backup/recovery
- Engine: MySQL Server
- Documentation track: MySQL 8.4 LTS Reference Manual
- Last reviewed: 2027-01-02

## 1. Version policy

This module uses MySQL 8.4 LTS as a conservative, long-term-support documentation track, not as the newest release line. MySQL's release policy distinguishes LTS (5 years premier plus 3 years extended support under Oracle's policy, focused on bug and security fixes without feature additions or removals within an LTS series) from Innovation releases; the current release numbering and preferred LTS line may evolve independently of this pinned 8.4 documentation baseline. Resolve the exact server version and support channel from the deployed product and [official release policy](../../sources/registry.md#src-mysql-releases) before applying operational recommendations.

MySQL behavior depends on server version, edition, configuration, storage engine, client, and replication topology. The statements below explicitly identify InnoDB behavior where relevant.

## 2. InnoDB and transactional behavior

InnoDB is the default storage engine in MySQL 8.4 and supports ACID transactions, commit/rollback, crash recovery, row-level locking, and MVCC-based consistent reads. Verify the storage engine of each table; MySQL supports multiple storage engines with different capabilities.

Do not assume that every table in a MySQL instance is transactional merely because InnoDB is the default. A mixed-engine transaction can have different rollback and consistency properties.

## 3. Isolation and concurrency

InnoDB supports READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, and SERIALIZABLE. Its default isolation level is REPEATABLE READ. Consistent non-locking `SELECT` reads use MVCC snapshots, while locking reads (`SELECT ... FOR UPDATE` / `FOR SHARE`) and writes use record, gap, and next-key locks depending on isolation level, indexes, and query shape (preventing phantoms for locking reads under REPEATABLE READ; missing indexes can expand lock scope).

Use the MySQL 8.4 manual for the exact locking behavior. Test concurrent operations under the production isolation level. Handle deadlocks and lock wait timeouts by retrying a complete, safe transaction; do not repeat external side effects inside a retryable transaction closure.

## 4. Integrity and query behavior

Use primary keys, unique constraints, foreign keys, NOT NULL, and CHECK constraints where supported by the target version and engine. Inspect generated SQL and indexes. Eloquent or another ORM does not remove the need to understand MySQL dialect behavior, collation, character set, strict SQL mode, and engine-specific constraints.

InnoDB uses clustered indexes and secondary indexes; index design affects both lookup and write cost. Measure query plans and representative workloads before adding or removing indexes.

## 5. Privileges and network security

MySQL privileges can be granted at global, database, table, column, and routine scopes, with static and dynamic privilege categories. Prefer narrowly scoped application accounts and separate migration, backup, monitoring, and administrative credentials.

Use TLS for client/server connections across untrusted networks, restrict listener exposure, and avoid granting broad administrative privileges to application accounts. Verify effective grants rather than relying on naming conventions.

## 6. Backup and recovery

mysqldump creates logical backups. With `--single-transaction`, it starts a consistent transaction for transactional tables such as InnoDB; it does not guarantee a consistent snapshot for nontransactional tables and is mutually exclusive with `--lock-tables`. Combining `--single-transaction` with `--source-data` (replacing legacy `--master-data`) captures binary-log coordinates for point-in-time recovery via a brief initial global read lock (`FLUSH TABLES WITH READ LOCK`). Concurrent DDL such as ALTER, CREATE, DROP, RENAME, or TRUNCATE during the dump can invalidate the result.

Logical dumps are useful for portability and smaller datasets but may restore slowly at scale. Evaluate physical backup and binary-log/PITR approaches for larger or higher-criticality systems. Test restore procedures and record the achieved recovery point and time.

## 7. Verification checklist

- Resolve server version, edition, storage engine per table, SQL mode, collation, and connection settings.
- Verify the effective isolation level and test race conditions.
- Inspect constraints, foreign keys, and indexes on the actual engine.
- Review effective grants and TLS configuration.
- Verify backup consistency assumptions, especially mixed storage engines and concurrent DDL.
- Restore backups into an isolated instance and measure achieved RPO/RTO.

## 8. References

- [SRC-MYSQL-84-DOCS](../../sources/registry.md#src-mysql-84-docs)
- [SRC-MYSQL-RELEASES](../../sources/registry.md#src-mysql-releases)
- [SRC-MYSQL-84-INNODB](../../sources/registry.md#src-mysql-84-innodb)
- [SRC-MYSQL-84-ISOLATION](../../sources/registry.md#src-mysql-84-isolation)
- [SRC-MYSQL-84-PRIVILEGES](../../sources/registry.md#src-mysql-84-privileges)
- [SRC-MYSQL-84-MYSQLDUMP](../../sources/registry.md#src-mysql-84-mysqldump)
