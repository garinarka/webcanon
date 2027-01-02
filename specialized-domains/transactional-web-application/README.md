# Transactional Web Application Domain

- Status: Proposed
- Maturity: `in-progress` (domain baseline; sector-specific requirements pending)
- Scope: Web applications that create, modify, approve, reserve, purchase, submit, or otherwise persist consequential business state
- Last reviewed: 2027-01-02

## 1. Domain characteristics

A transactional web application accepts commands that change business state and exposes queries that report that state. Examples may include bookings, orders, applications, payments, registrations, and workflow submissions.

This profile is about consequential state changes, not a specific industry. It does not imply that every application needs payments, approvals, multi-tenancy, event sourcing, or a particular database.

## 2. Discover the business rules first

Before implementation, identify:
- actors and their permitted actions;
- business entities and ownership;
- valid states and allowed transitions;
- invariants that must remain true under concurrent requests;
- time, expiry, cancellation, and rescheduling rules;
- duplicate-submission and retry behavior;
- external systems and failure/reconciliation paths;
- data classification, retention, and audit obligations.

Use stakeholder-confirmed language and acceptance criteria. Do not turn examples into requirements without validation.

## 3. State transitions and invariants

Represent consequential workflows as explicit state transitions. For each transition, define:
- source state and permitted target state;
- actor/authorization requirements;
- preconditions and business validation;
- side effects and transaction boundary;
- duplicate/retry semantics;
- observable outcome and audit evidence.

Enforce durable invariants at the persistence boundary where the database can express them, while retaining application-level validation and authorization. Constraints do not replace authorization checks.

Avoid relying on a sequence of independent reads and writes when concurrent requests could violate a rule. Use unique constraints, conditional updates, appropriate locking, optimistic concurrency, or engine-specific isolation as justified by the invariant and measured workload.

## 4. Idempotency and duplicate requests

For operations that may be retried by browsers, clients, queues, or external providers, define whether repeating the same request should create another effect.

Where duplicate effects are unacceptable, design an idempotency strategy with:
- a clearly scoped idempotency key;
- binding between the key and the intended actor/operation;
- request identity or payload consistency checks;
- atomic persistence of the key and operation outcome;
- defined expiry/retention and replay response behavior;
- protection against concurrent use of the same key.

Reusing an existing idempotency key with a different request payload must be rejected as a conflict/error rather than silently replaying the prior outcome or executing again. A concurrent request arriving while the first request for the same key is still in flight must be serialized or rejected (for example, returning a conflict or retry-later response using an atomic in-progress state or lock) rather than executing duplicate side effects in parallel.

A unique key alone is not a complete idempotency design. The persistence and response behavior must be atomic enough for the required guarantee.

## 5. External side effects and distributed workflows

A local database transaction cannot roll back an email, payment-provider request, message already delivered, or external API call. Define what happens when a local commit succeeds but an external effect fails, or vice versa.

Use outbox/inbox, provider idempotency, reconciliation, retries, or compensating actions where justified. Retries must be bounded and safe; do not repeat non-idempotent side effects inside a transaction retry closure.

Do not claim exactly-once delivery merely because a queue or provider supports retries. Document delivery semantics, duplicate handling, and reconciliation.

## 6. Security, privacy, and auditability

- Authorize every state-changing operation against the actor, resource, and requested transition.
- Apply server-side validation; client-side checks are usability aids only.
- Protect session, CSRF, and API authentication boundaries according to the chosen delivery model.
- Minimize collected personal data and define purpose, access, retention, deletion, and disclosure rules.
- Avoid logging secrets, payment credentials, authentication tokens, or unnecessary sensitive payloads.
- Record security-relevant and business-critical events with trustworthy actor, action, target, outcome, and time context.
- Protect audit records from unauthorized modification and define retention/access controls.

The exact legal basis and retention period are jurisdiction- and business-specific; obtain authoritative requirements rather than assuming a generic policy.

## 7. Verification strategy

Prioritize tests that exercise invariants and failure modes:
- valid and invalid state transitions;
- authorization for allowed and denied actors;
- duplicate and replayed requests;
- simultaneous conflicting updates and race conditions;
- transaction rollback and partial failure;
- external provider timeout, retry, duplicate callback, and reconciliation;
- expiry, cancellation, and time-zone boundaries;
- audit completeness without sensitive-data leakage;
- backup restoration and recovery objectives for critical records.

Use unit tests for domain decisions, integration tests for database constraints/transactions, and end-to-end tests for critical user workflows. Passing tests are evidence only for the tested versions, scenarios, and environment.

## 8. Composition guidance

This domain module may be composed with:
- a suitable architecture pattern such as modular monolith or hexagonal architecture;
- a language and framework module;
- a relational or other database module selected from actual project requirements;
- infrastructure modules for the actual runtime and deployment;
- secure-engineering and QA modules according to risk.

It does not mandate CQRS, event sourcing, microservices, distributed transactions, or a specific vendor.

## 9. References

- [Relational database foundations](../../databases/relational/README.md)
- [PostgreSQL database ecosystem](../../databases/postgresql/README.md)
- [MySQL database ecosystem](../../databases/mysql/README.md)
- [Global web security](../../core/web-security/README.md)
- [QA Control Plane](../../quality-assurance/README.md)
- [SRC-MICROSOFT-DOMAIN-ANALYSIS](../../sources/registry.md#src-microsoft-domain-analysis)
- [SRC-MICROSOFT-ARCH-STYLES](../../sources/registry.md#src-microsoft-arch-styles)
