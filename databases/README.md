# Database Engineering Knowledge

- Status: Proposed
- Maturity: `in-progress` (database domain baseline established; engine modules are being researched)
- Scope: Data modeling, integrity, transactions, concurrency, query behavior, security, backup, recovery, and engine-specific behavior
- Last reviewed: 2027-01-02

## 1. Purpose

Database modules provide version-aware guidance for systems that persist, query, and protect application data. They distinguish relational concepts from the behavior of a particular database engine, storage engine, driver, ORM, or managed service.

A database abstraction does not erase engine-specific semantics. Application code must be verified against the actual engine and version used in each environment.

## 2. Module map

| Area | Module | Coverage |
|---|---|---|
| Relational foundations | [Relational databases](./relational/README.md) | Modeling, constraints, transactions, concurrency, backup and recovery |
| Engine | [PostgreSQL 19.x](./postgresql/README.md) | Initial PostgreSQL version-aware baseline |
| Engine | [MySQL 8.4 LTS](./mysql/README.md) | Initial MySQL LTS baseline |

PostgreSQL 19.x is the current major release at the review date; PostgreSQL 18.x remains supported. MySQL 8.4 is selected as an LTS documentation track, not as a claim that it is the newest MySQL release.

## 3. Inheritance and boundaries

Database knowledge inherits applicable Global Core, language, framework, and library knowledge. It must:
- distinguish SQL concepts from dialect-specific syntax and semantics;
- identify server version, storage engine, extensions, configuration, and client/driver versions where relevant;
- state transaction and isolation behavior precisely;
- treat constraints as data-integrity controls, not substitutes for application authorization;
- distinguish logical backups, physical backups, replication, and point-in-time recovery;
- avoid assuming that ORM behavior is identical across database engines.

Framework ORM integrations belong to framework modules. Database engine behavior belongs here. Deployment, storage, network, and managed-service operations belong to infrastructure modules.

## 4. Compatibility and verification

Resolve the actual server version and engine from deployment evidence, not only from migration files or local development configuration. Verify schema changes, query plans, isolation behavior, backup consistency, and restore procedures against the target engine/version.

A passing ORM test suite does not prove production database compatibility, recoverability, or performance.

## 5. Current limitations

No database detector, schema analyzer, migration auditor, query-plan analyzer, backup verifier, or automated engine compatibility checker exists. PostgreSQL and MySQL modules are initial baselines, not exhaustive DBA runbooks.

## 6. Related documents

- [Framework Ecosystems](../frameworks/README.md)
- [Library and Ecosystem Knowledge](../libraries/README.md)
- [Infrastructure Engineering](../infrastructure/README.md)
- [Source registry](../sources/registry.md)
- [QA Control Plane](../quality-assurance/README.md)
