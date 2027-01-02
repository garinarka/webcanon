# Modular Monolith

- Status: Proposed
- Maturity: `in-progress` (pattern baseline; implementation-specific guidance pending)
- Scope: Internal module boundaries, dependency rules, data ownership, and evolution of a single deployable application
- Last reviewed: 2027-01-02

## 1. Intent

A modular monolith is an application deployed as one unit while maintaining explicit internal modules around business capabilities or cohesive responsibilities. It seeks to preserve the operational simplicity of a single deployable while reducing uncontrolled coupling inside the codebase.

The word *modular* describes enforceable design boundaries, not merely folders, namespaces, packages, or naming conventions.

## 2. When it may fit

Consider this pattern when:
- the product is one cohesive application or bounded context;
- one team or a small number of closely coordinated teams can own the codebase;
- independent service deployment is not yet a demonstrated requirement;
- local transactions and straightforward operational workflows are valuable;
- the system needs stronger internal boundaries than an unstructured monolith provides.

It may be a poor fit when independent deployment, separate scaling, fault isolation, or autonomous team ownership are proven requirements that cannot be met adequately within one deployment unit.

## 3. Boundary design

Define modules around business capabilities and stable responsibilities rather than technical file types alone. For each module, document:
- purpose and owned business concepts;
- public application interfaces;
- data and invariants it owns;
- allowed dependencies and prohibited dependency directions;
- events or integration contracts it exposes;
- tests that verify its public behavior and boundary rules.

Prefer one clear owner for each invariant and authoritative write path. Avoid multiple modules directly mutating another module's internal tables or depending on its private implementation.

A module may use internal layers, but its public contract should not expose persistence details unnecessarily. Cross-module interaction should use intentional interfaces, application services, or domain events where justified.

## 4. Data and transaction boundaries

A single relational database can be used by a modular monolith, but a shared database does not automatically create modularity. Table ownership, write authority, schema-change coordination, and cross-module queries still need explicit rules. Cross-module foreign keys and direct SQL joins across module-owned tables create schema-level coupling; treat them as intentional, reviewed decisions and prefer identifier references, public module contracts, or explicit read models where strict decoupling is required.

Local transactions can simplify invariants spanning operations within one database transaction. Do not assume a database transaction can atomically include external APIs, email, payment gateways, or message brokers. Use outbox/inbox, idempotency, or compensation patterns when the workflow requires reliable coordination with external effects.

Do not introduce separate databases per module solely to imitate microservices. Storage separation adds operational and consistency costs and should follow a real ownership or scaling requirement.

## 5. Dependency and enforcement rules

- Dependencies should point through stable module contracts, not reach into private internals.
- Cyclic module dependencies should be treated as a design warning and resolved or explicitly justified.
- Shared utility modules must not become uncontrolled dumping grounds for domain logic.
- Avoid a universal shared model that couples unrelated business concepts.
- Enforce important boundaries with architecture tests, static analysis, package visibility, or code review where the stack supports them.
- Record exceptions and their rationale.

A diagram or directory structure alone does not prove that dependencies obey the intended boundaries.

## 6. Evolution and trade-offs

A modular monolith can remain a long-lived architecture. It does not have to be a temporary step toward microservices.

Extract a service only when a candidate boundary has independent ownership, a stable contract, a justified deployment or scaling need, and an understood data consistency strategy. Extraction introduces network failure, latency, observability, deployment, versioning, and eventual-consistency concerns; it is not a free refactor.

## 7. Verification checklist

- Can each module's purpose, owner, public interface, and data ownership be stated?
- Are dependency directions explicit and checked?
- Can a module change without broad unrelated changes?
- Are cross-module invariants and transactions documented?
- Are external side effects handled safely?
- Are module boundaries tested rather than inferred from folder names?
- Is the current deployment model still aligned with operational needs?

## 8. References

- [SRC-MICROSOFT-ARCH-STYLES](../../sources/registry.md#src-microsoft-arch-styles)
- [SRC-MICROSOFT-WEB-ARCH](../../sources/registry.md#src-microsoft-web-arch)
- [Database engineering](../../databases/README.md)
- [Transactional web application domain](../../specialized-domains/transactional-web-application/README.md)
