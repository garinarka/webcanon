# Composable Project Profiles

- Status: Proposed
- Maturity: `in-progress` (human-readable composition model; resolver and manifest schema pending)
- Scope: Selecting and composing technology, architecture, domain, database, infrastructure, and assurance modules
- Last reviewed: 2027-01-02

## 1. Purpose

A project profile describes a target application's context and selects the canonical WebCanon modules relevant to it. Profiles are composition records, not duplicated knowledge bases and not executable deployment manifests.

A profile must state why each module applies, which modules are required or optional, what assumptions remain unresolved, and which evidence should confirm the selection.

## 2. Profile dimensions

A profile may compose independent dimensions:

| Dimension | Responsibility | Example |
|---|---|---|
| Technology | Language, framework, library/ecosystem | PHP + Laravel |
| Architecture | Structural constraints and dependency patterns | Modular monolith |
| Domain | Business workflows and invariants | Transactional web application |
| Data | Database engine and data-management behavior | PostgreSQL or MySQL/InnoDB |
| Infrastructure | Runtime, network, container, and operations | Nginx + PHP-FPM; Docker when used |
| Assurance | Risk, security, quality attributes, verification | QA Control Plane + applicable security modules |

The dimensions are composable, not a mandatory linear hierarchy. A project may have multiple languages, frameworks, databases, services, or workspaces. Each selection must be scoped to the relevant application, service, or workspace when necessary.

## 3. Profile selection and evidence

Select a profile from inspected project evidence and confirmed requirements:
- manifests and lockfiles;
- runtime and framework configuration;
- deployment descriptors and container files;
- database connection/configuration evidence;
- source structure and dependency boundaries;
- stakeholder-confirmed business workflows and constraints.

A framework name alone does not establish its version, runtime, database, architecture, or deployment topology. Mark missing or conflicting evidence as unknown/ambiguous and request clarification when it changes the recommendation.

A reference profile is a starting point. It must be reconciled with the actual repository before applying its modules.

## 4. Profile document contract

Until a versioned machine-readable manifest is approved through a later ADR, author profiles as Markdown using these sections:

1. Identity: stable profile ID, title, status, maturity, scope, review date.
2. Intent and non-goals.
3. Applicability and disqualifying conditions.
4. Required modules: canonical module path, reason, and evidence needed.
5. Optional/conditional modules: activation condition and trade-off.
6. Constraints and assumptions.
7. Conflict and precedence notes.
8. Risk and verification focus.
9. Known gaps and unresolved questions.
10. References.

Use stable module paths and link to canonical modules. Do not invent manifest keys, version syntax, dependency resolution rules, or machine-readable guarantees.

## 5. Composition rules

- Global governance, legal obligations, and applicable security constraints remain mandatory.
- A profile may narrow optional recommendations but cannot weaken mandatory controls.
- Version-specific technology modules specialize generic guidance only within their scope.
- Architecture and domain modules are peer dimensions; neither automatically overrides the other.
- Database and infrastructure modules are selected from actual system topology, not inferred from framework choice.
- Required dependencies must be present; optional dependencies must include an activation condition.
- Conflicts must be surfaced and resolved using scope, evidence, version applicability, and documented rationale.
- Do not duplicate inherited content in a profile.
- Do not select a pattern solely because a reference profile includes it.

## 6. Profile lifecycle

1. Inspect the target project and gather evidence.
2. Identify application/workspace boundaries.
3. Select or compose a candidate profile.
4. Resolve technology versions and module applicability.
5. Review assumptions, exclusions, conflicts, and risk.
6. Confirm material choices with the user or project owner.
7. Load only the applicable canonical modules.
8. Record deviations and verification evidence.
9. Revisit the profile when technology, domain, deployment, or risk changes.

The lifecycle is currently a documented workflow. No profile resolver or automatic detector is implemented.

## 7. Initial reference profile

[PHP + Laravel transactional web application](./reference/php-laravel-transactional-web-application.md) demonstrates composition across technology, architecture, domain, database, infrastructure, and assurance dimensions. It is illustrative and does not imply a default database, deployment platform, or architecture for all Laravel projects.

## 8. Related documents

- [Profile composition model](../docs/architecture/profile-composition.md)
- [Knowledge inheritance and composition](../docs/architecture/knowledge-inheritance.md)
- [Architecture patterns](../architecture-patterns/README.md)
- [Specialized domains](../specialized-domains/README.md)
- [System architecture](../docs/architecture/system-architecture.md)
- [Source registry](../sources/registry.md)
