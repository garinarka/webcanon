# Knowledge Inheritance and Composition Model

- Status: Proposed
- Maturity: `planned` (conceptual model; resolver implementation pending)
- Scope: Knowledge hierarchy, composition, precedence, and resolution lifecycle

## 1. Purpose

This document defines how WebCanon knowledge is expected to be inherited and composed for a target project. The model aims to avoid duplicated guidance while ensuring that cross-cutting rules remain applicable to technology-specific projects.

## 2. Inheritance hierarchy

```mermaid
flowchart TD
    Core[Global Core]
    Lang[Programming Language]
    Framework[Framework]
    Ecosystem[Library and Ecosystem]
    Profile[Project Profile]
    Core --> Lang
    Lang --> Framework
    Framework --> Ecosystem
    Ecosystem --> Profile
```

The hierarchy is a default conceptual path, not a strict single-parent tree. A project can use multiple libraries, databases, infrastructure providers, and domain modules. These are composed as additional dimensions.

## 3. Composition model

A resolved project context may contain:

- Global Core modules that apply to all relevant projects.
- One or more language modules.
- One or more framework modules.
- Library and ecosystem modules.
- Database and infrastructure modules.
- Architecture-pattern modules.
- Specialized-domain modules.
- A project profile that selects and configures the applicable modules.

A profile declares references and constraints; it should not copy entire inherited documents.

## 4. Precedence and conflict handling

The following rules are proposed:

1. Legal, security, and WebCanon governance constraints are mandatory boundaries and cannot be overridden by a lower-level profile or target-project constraint.
2. Explicit target-project constraints and profiles may narrow the applicable solution space or opt out of non-mandatory recommendations and optional practices (with recorded rationale), but must not weaken mandatory legal, security, or WebCanon governance requirements.
3. Version-specific official documentation takes precedence over generic examples for behavior that changed between versions.
4. Framework or library guidance specializes language-level guidance only within that framework or library's scope.
5. For cross-dimensional (peer-module) conflicts (for example, framework vs library, database vs ORM, or architecture pattern vs framework default), vertical inheritance alone does not decide precedence; resolve using scope specificity, version-matched authoritative sources, and explicit profile configuration, recording the rationale.
6. When sources conflict, record the conflict, source authority, version applicability, and rationale. Do not silently select whichever instruction is more convenient.
7. If the conflict cannot be resolved with sufficient evidence, surface it as an unresolved issue and ask for clarification where it affects implementation.

This is a proposed policy. Detailed source authority classes and conflict algorithms belong to governance work.

## 5. Technology and version context

A project context should record, where applicable:

| Field | Example |
|---|---|
| Languages | PHP, TypeScript |
| Language versions | PHP 8.3.x, TypeScript 5.x |
| Frameworks | Laravel 11.x, Next.js 15.x |
| Runtimes | PHP-FPM 8.3, Node.js 22.x |
| Package managers | Composer, npm |
| Database | PostgreSQL 16.x |
| Rendering/router mode | Next.js App Router |
| Evidence | composer.lock, package-lock.json, next.config.*, config/database.php |

The values above illustrate a polyglot example only. Actual values must be detected from project files or confirmed by the user. Multi-stack or monorepo target projects may require multiple values per field or scoped sub-contexts per workspace or service; exact scoping rules are tracked as an open design question in [WebCanon System Architecture](./system-architecture.md).

Detection should prefer explicit, machine-readable evidence such as manifests, lockfiles, runtime configuration, and framework configuration. If evidence is absent or contradictory, mark the value unknown or ambiguous rather than guessing.

## 6. Module metadata (initial conceptual fields)

A future module manifest should be able to express:

- Stable module identifier.
- Display name and concise purpose.
- Module type and domain.
- Maturity/status (using the controlled labels in [WebCanon README](../../README.md): `planned`, `in-progress`, `verified`, `needs-review`).
- Supported technology and version ranges.
- Required and optional dependencies.
- Inherited or related modules.
- Source references and review metadata.
- Conflict or supersedence declarations.
- License and reuse constraints.
- Validation rules and evidence requirements.

This list is a design requirement, not a finalized schema. The schema must be specified and versioned through a later ADR before tooling depends on it.

## 7. Resolution lifecycle

```mermaid
flowchart TD
    Start[Project inspected] --> Detect[Detect stack and versions]
    Detect --> Confidence{Evidence sufficient?}
    Confidence -- No --> Clarify[Mark unknown or request clarification]
    Clarify --> Proceed{Can proceed safely?}
    Proceed -- No --> Pause[Pause resolution until clarified]
    Proceed -- Yes --> Profile[Select or compose profile]
    Confidence -- Yes --> Profile
    Profile --> Collect[Collect inherited and optional modules]
    Collect --> Filter[Filter by version and applicability]
    Filter --> Conflict{Conflicts found?}
    Conflict -- Yes --> Resolve[Apply governance and record rationale]
    Resolve --> Resolved{Resolved with evidence?}
    Resolved -- Yes --> Order[Order resolved modules]
    Resolved -- No --> Escalate[Surface unresolved conflict and request clarification]
    Escalate --> Order
    Conflict -- No --> Order
    Order --> Output[Produce resolved knowledge context]
```

A future resolver must provide explainability: it should be possible to inspect why a module was selected, excluded, or superseded. Unresolved conflicts surfaced at `Escalate` remain explicitly flagged in the resolved context and block implementation where they materially affect the change.

## 8. Non-goals

- Profiles are not a substitute for project discovery.
- Inheritance does not mean every rule applies unchanged to every descendant technology.
- A module's presence does not prove that its recommendations have been implemented.
- A detected version does not guarantee that all dependencies are compatible.
- The initial hierarchy does not preclude multi-dimensional composition.

## 9. Acceptance criteria

- Global and technology-specific knowledge responsibilities are distinct.
- Multi-technology projects can compose multiple modules.
- Profiles reference modules rather than duplicating them.
- Ambiguous detection and unresolved conflicts remain visible.
- Version and source applicability are considered during resolution.

## 10. Related documents

- [WebCanon System Architecture](./system-architecture.md)
- [AI Agent Execution Lifecycle](../workflows/agent-execution-lifecycle.md)
- [ADR 0001: Adopt a Modular Monorepo](../decisions/0001-modular-monorepo.md)
- [ADR 0002: Keep Canonical Knowledge Independent from Agent Adapters](../decisions/0002-canonical-knowledge-and-agent-adapters.md)
- [WebCanon README](../../README.md)
