# Profile Composition Model

- Status: Proposed
- Maturity: `in-progress` (human-readable model; formal manifest and resolver pending)
- Scope: Composition of technology, architecture, domain, data, infrastructure, and assurance modules
- Last reviewed: 2027-01-02

## 1. Purpose

The original inheritance hierarchy provides a useful default path for technology-specific knowledge:

`Global Core → Language → Framework → Library / Ecosystem`

Real projects also require peer knowledge dimensions such as databases, infrastructure, architecture patterns, specialized domains, and assurance controls. These dimensions cannot be represented accurately as a single-parent inheritance tree.

This document defines a multidimensional composition model for project profiles. It does not define a machine-readable schema or executable resolver.

## 2. Logical composition

```mermaid
flowchart TB
    Core[Global Core] --> Tech[Technology context]
    Tech --> Lang[Language]
    Lang --> Framework[Framework]
    Framework --> Library[Library / Ecosystem]

    Architecture[Architecture patterns] --> Profile[Project profile]
    Domain[Specialized domain] --> Profile
    Data[Database knowledge] --> Profile
    Infra[Infrastructure knowledge] --> Profile
    Assurance[Governance, security and QA] --> Profile
    Library --> Profile
    Core --> Profile

    Project[Inspected project and confirmed requirements] --> Profile
    Profile --> Resolve[Applicability, version and conflict review]
    Resolve --> Context[Selected knowledge context]
```

The diagram illustrates logical composition, not a strict runtime dependency graph. A profile selects multiple dimensions and may scope them to an application, service, or workspace in a monorepo.

## 3. Composition dimensions

- **Technology:** languages, frameworks, libraries, runtimes, package managers.
- **Architecture:** structural patterns and dependency constraints.
- **Domain:** business concepts, invariants, workflows, and domain risks.
- **Data:** database engines, storage semantics, data lifecycle, and recovery.
- **Infrastructure:** network, runtime, deployment, platform, and operations.
- **Assurance:** source governance, secure engineering, quality attributes, risk, verification, and evidence.

Global Core and governance constraints apply across the composition. Technology inheritance remains useful inside its own dimension; it does not automatically decide conflicts between peer dimensions.

## 4. Selection semantics

Each profile module reference must be classified as one of:
- **Required:** applies whenever the profile is valid.
- **Conditional:** applies only when a stated condition is evidenced.
- **Optional:** may be selected with a documented reason.
- **Excluded:** deliberately not selected, with rationale where the exclusion affects expectations.

A profile must also identify scope (whole project, service, workspace, or component), applicability evidence, version constraints when known, and unresolved assumptions.

Do not treat a module link as proof that the target project actually uses the technology. Do not load every module listed in a reference profile without inspecting the project.

## 5. Resolution and conflict handling

1. Inspect project files, configuration, deployment evidence, and stakeholder-confirmed requirements.
2. Establish application/service/workspace boundaries.
3. Resolve actual technology and version evidence; mark ambiguity explicitly.
4. Select architecture and domain modules from business and quality requirements.
5. Select database and infrastructure modules from actual topology and deployment evidence.
6. Apply global governance, source authority, security, and QA constraints.
7. Resolve peer-module conflicts using scope specificity, version-matched authoritative evidence, and explicit project constraints.
8. Record unresolved conflicts rather than silently choosing a convenient answer.
9. Produce the selected knowledge context and a list of exclusions/assumptions.

Legal obligations, mandatory security controls, and WebCanon governance requirements cannot be weakened by a profile. Project constraints may narrow optional recommendations but do not override higher-priority obligations.

## 6. Multi-stack and monorepo scoping

A monorepo may contain multiple applications or services with different runtimes, frameworks, databases, and deployment paths. A single repository-wide profile may therefore be too coarse.

Profiles should identify the scope of each module reference. Where services or workspaces differ materially, define sub-contexts and a shared project-level context for cross-cutting requirements. Do not infer that all packages share one runtime or database merely because they share a repository.

## 7. Profile document contract

Until a formal manifest schema is approved, profiles are Markdown documents following the contract in [Profiles](../../profiles/README.md). The document format is intentionally human-readable and reviewable. No automation may depend on undocumented frontmatter or guessed field names.

## 8. Non-goals and open decisions

This model does not:
- establish a formal metadata schema;
- define semantic version-range syntax;
- define automatic dependency solving or conflict precedence algorithms;
- guarantee technology detection;
- establish independent versioning for modules, profiles, skills, or packages;
- certify that a profile fits a project.

Those decisions require implementation research and a separate ADR when tooling needs them.

## 9. References

- [System architecture](./system-architecture.md)
- [Knowledge inheritance and composition](./knowledge-inheritance.md)
- [Profiles](../../profiles/README.md)
- [Architecture patterns](../../architecture-patterns/README.md)
- [Specialized domains](../../specialized-domains/README.md)
- [ADR 0005: Adopt multidimensional project profile composition](../decisions/0005-multidimensional-profile-composition.md)
