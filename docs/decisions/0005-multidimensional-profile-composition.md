# ADR 0005: Adopt Multidimensional Project Profile Composition

- Status: Proposed
- Date: 2027-01-02
- Decision owners: WebCanon maintainers
- Supersedes: None

## Context

WebCanon's initial knowledge hierarchy describes inheritance across Global Core, language, framework, library/ecosystem, and project profile. The repository now also contains database and infrastructure knowledge. Architecture patterns and specialized domains are being introduced.

These knowledge areas are not all parent/child levels in one hierarchy. A transactional Laravel application, for example, may compose PHP and Laravel guidance with a domain profile, an architecture pattern, one active database engine, deployment-specific infrastructure, and QA/security controls. Treating them as a strict linear chain obscures peer relationships and creates false assumptions.

The system architecture also defers a formal machine-readable module manifest until its requirements and resolver behavior are understood.

## Decision

Adopt a **multidimensional composition model** for project profiles.

Profiles may select modules across technology, architecture, domain, data, infrastructure, and assurance dimensions. Each reference must identify its applicability, scope, selection class (required, conditional, optional, or excluded), rationale, and evidence needed to validate it.

Keep the existing technology inheritance path as a useful default within the technology dimension. Do not reinterpret databases, infrastructure, architecture patterns, or specialized domains as mandatory descendants of a framework.

For this phase, profiles remain human-readable Markdown documents. Do not introduce an executable manifest schema, dependency resolver, automatic profile detector, or machine-readable frontmatter contract. A future ADR must define those contracts before tooling depends on them.

## Rationale

- Represents real projects that combine several peer engineering concerns.
- Avoids implying that a framework determines its database or deployment topology.
- Supports multiple services and workspaces in polyglot monorepos.
- Keeps canonical knowledge modular and avoids profile-level duplication.
- Preserves the ability to automate composition later without prematurely locking a schema.

## Consequences

### Positive

- Profiles can explain why each knowledge module applies.
- Conditional modules and unresolved assumptions remain visible.
- Database and infrastructure selection can follow actual deployment evidence.
- Architecture and domain guidance can be composed without forcing a single pattern.

### Trade-offs

- Human-readable profiles are not yet machine-resolvable.
- Cross-dimensional conflicts require explicit review until resolver rules are designed.
- Profile authors must maintain module links and applicability rationale.
- Large projects may need scoped sub-profiles.

## Guardrails

- Global governance, legal obligations, and applicable mandatory security constraints cannot be overridden by a profile.
- Do not assume versions, database engines, infrastructure, or architecture from a framework name.
- Do not load every module in a reference profile without inspecting the target project.
- Do not duplicate canonical knowledge in profiles.
- Do not claim that profile selection or resolution is automated.
- Record scope and evidence for module applicability.
- Use separate scoped contexts when monorepo workspaces materially differ.

## Alternatives considered

### Preserve a strict linear inheritance tree

Rejected because databases, infrastructure, architecture patterns, and domain guidance are peer dimensions rather than universal framework descendants.

### Introduce a formal YAML/JSON manifest immediately

Deferred because dependency semantics, version ranges, conflict handling, and monorepo scoping remain open design questions. A premature schema would constrain tooling before those requirements are validated.

### Create a separate profile per framework/database combination

Rejected as a default because it multiplies near-duplicate profiles and couples domain/architecture guidance to incidental technology choices.

## Revisit triggers

Revisit this decision when:
- a profile resolver or CLI requires machine-readable module metadata;
- multi-stack repository use cases expose unresolved scoping problems;
- cross-dimensional conflict handling requires deterministic automation;
- independent module/profile versioning is designed.

## Related documents

- [Profile composition model](../architecture/profile-composition.md)
- [Knowledge inheritance and composition](../architecture/knowledge-inheritance.md)
- [Profiles](../../profiles/README.md)
- [System architecture](../architecture/system-architecture.md)
- [ADR 0001: Adopt a Modular Monorepo](./0001-modular-monorepo.md)
- [ADR 0002: Keep Canonical Knowledge Independent from Agent Adapters](./0002-canonical-knowledge-and-agent-adapters.md)
- [ADR 0003: Establish Source Governance and Provenance](./0003-source-governance-and-provenance.md)
- [ADR 0004: Establish a Risk-Based Quality Assurance Control Plane](./0004-risk-based-quality-assurance-control-plane.md)
- [Conflict resolution policy](../../governance/conflict-resolution-policy.md)
