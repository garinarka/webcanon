# Architecture Pattern Knowledge

- Status: Proposed
- Maturity: `in-progress` (initial pattern selection guidance; additional patterns pending)
- Scope: Reusable architecture styles and patterns, their constraints, trade-offs, and applicability
- Last reviewed: 2027-01-02

## 1. Purpose

Architecture-pattern modules describe reusable structures for organizing software components and dependencies. They explain the forces a pattern addresses, the constraints it introduces, the costs it creates, and the evidence needed to decide whether it fits a particular system.

A pattern is not a universal best practice or a mandatory blueprint. Select patterns from domain complexity, quality attributes, team capability, operational constraints, and lifecycle needs—not from popularity or aesthetic preference.

## 2. Initial pattern catalogue

| Pattern | Module | Main concern |
|---|---|---|
| Modular monolith | [Modular monolith](./modular-monolith/README.md) | Strong internal module boundaries within one deployable application |
| Hexagonal architecture | [Hexagonal architecture](./hexagonal-architecture/README.md) | Isolating application/domain logic behind ports and adapters |

Layered architecture is described as a common structural option inside the pattern-selection guidance. It is not yet a separately governed implementation module.

## 3. Selection principles

- Start from business capabilities, important use cases, and prioritized quality attributes.
- Prefer the least complex structure that can satisfy known constraints and expected change.
- Define module/service ownership and dependency direction explicitly.
- Treat deployment boundaries, code boundaries, and domain boundaries as different decisions.
- Measure the cost of indirection, distributed communication, duplicated data, and operational tooling.
- Revisit a pattern when evidence shows its assumptions no longer hold.

Microservices, CQRS, event-driven architecture, and other patterns are not implied by adopting modularity or ports and adapters. They require separate problem statements and explicit trade-off analysis.

## 4. Inheritance and boundaries

Architecture patterns compose with language, framework, library, database, infrastructure, and domain knowledge. Pattern modules must not override legal, security, source-governance, or QA requirements.

Framework-specific implementation belongs in framework modules. Database engine behavior belongs in database modules. Runtime and deployment behavior belongs in infrastructure modules. A pattern module may link to those modules but should not duplicate their operational instructions.

## 5. Current limitations

The catalogue is intentionally small. It does not prescribe a single architecture for all WebCanon profiles, provide an architecture detector, or certify that a system conforms to a pattern.

## 6. References

- [SRC-MICROSOFT-ARCH-STYLES](../sources/registry.md#src-microsoft-arch-styles)
- [SRC-AWS-HEXAGONAL](../sources/registry.md#src-aws-hexagonal)
- [SRC-AWS-HEXAGONAL-BEST-PRACTICES](../sources/registry.md#src-aws-hexagonal-best-practices)
- [Knowledge inheritance and composition](../docs/architecture/knowledge-inheritance.md)
- [Profile composition model](../docs/architecture/profile-composition.md)
