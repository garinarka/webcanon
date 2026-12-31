# Knowledge Inheritance and Composition Model

- Status: Proposed
- Maturity: Conceptual model; resolver implementation pending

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

1. Legal, security, and repository-level governance constraints are mandatory boundaries and cannot be overridden by a lower-level profile.
2. Explicit project constraints may narrow the applicable solution space, but must not invalidate higher-priority security or legal requirements.
3. Version-specific official documentation takes precedence over generic examples for behavior that changed between versions.
4. Framework or library guidance specializes language-level guidance only within that framework or library's scope.
5. When sources conflict, record the conflict, source authority, version applicability, and rationale. Do not silently select whichever instruction is more convenient.
6. If the conflict cannot be resolved with sufficient evidence, surface it as an unresolved issue and ask for clarification where it affects implementation.

This is a proposed policy. Detailed source authority classes and conflict algorithms belong to governance work.

## 5. Technology and version context

A project context should record, where applicable:

| Field | Example |
|---|---|
| Language | PHP |
| Language version | 8.3.x |
| Framework | Laravel |
| Framework version | 11.x |
| Runtime | Node.js |
| Runtime version | 22.x |
| Package manager | npm |
| Database | PostgreSQL |
| Database version | 16.x |
| Rendering/router mode | Next.js App Router |
| Evidence | composer.lock, package-lock.json, configuration |

The values above are examples only. Actual values must be detected from project files or confirmed by the user.

Detection should prefer explicit, machine-readable evidence such as manifests, lockfiles, runtime configuration, and framework configuration. If evidence is absent or contradictory, mark the value unknown or ambiguous rather than guessing.

## 6. Module metadata (initial conceptual fields)

A future module manifest should be able to express:

- Stable module identifier.
- Display name and concise purpose.
- Module type and domain.
- Maturity/status.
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
    Confidence -- Yes --> Profile[Select or compose profile]
    Profile --> Collect[Collect inherited and optional modules]
    Collect --> Filter[Filter by version and applicability]
    Filter --> Conflict{Conflicts found?}
    Conflict -- Yes --> Resolve[Apply governance and record rationale]
    Conflict -- No --> Order[Order resolved modules]
    Resolve --> Order
    Order --> Output[Produce resolved knowledge context]
    Clarify --> Output
```

A future resolver must provide explainability: it should be possible to inspect why a module was selected, excluded, or superseded.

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
