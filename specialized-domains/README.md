# Specialized Domain Knowledge

- Status: Proposed
- Maturity: `in-progress` (initial domain profile baseline; additional domains pending)
- Scope: Business-domain invariants, workflows, risks, and domain-specific assurance concerns
- Last reviewed: 2027-01-02

## 1. Purpose

Specialized-domain modules describe the business meaning and risks that cannot be inferred from a technology stack alone. They complement language, framework, database, infrastructure, and architecture knowledge.

A domain profile should explain what the system does, which invariants matter, which workflows are consequential, and what evidence is needed to verify those behaviors. It should not prescribe a framework or database unless a separate technology profile composes those modules.

## 2. Initial domain catalogue

| Domain | Module | Initial focus |
|---|---|---|
| Transactional web applications | [Transactional web application](./transactional-web-application/README.md) | Stateful workflows, data integrity, concurrency, idempotency, external effects, auditability |

## 3. Domain modeling principles

- Use domain language supplied or confirmed by stakeholders; do not invent business rules.
- Distinguish entities, value concepts, state transitions, invariants, and policies.
- Identify actors, permissions, trust boundaries, and ownership of sensitive data.
- Model exceptional, duplicate, concurrent, expired, and partially completed workflows.
- Record regulatory, contractual, safety, and jurisdictional requirements only when applicable and evidenced.
- Link domain invariants to acceptance criteria, implementation boundaries, and verification evidence.

## 4. Boundaries

Domain knowledge is not a substitute for legal advice, threat modeling, privacy assessment, or stakeholder validation. Generic domain guidance must not be presented as a complete specification for a particular business.

Technology implementation belongs in technology modules. Reusable software structures belong in architecture-pattern modules. Project-specific choices belong in profiles and must retain explicit assumptions.

## 5. Related documents

- [Architecture patterns](../architecture-patterns/README.md)
- [Profile composition model](../docs/architecture/profile-composition.md)
- [Profiles](../profiles/README.md)
- [Database engineering](../databases/README.md)
- [QA Control Plane](../quality-assurance/README.md)
- [Source registry](../sources/registry.md)
