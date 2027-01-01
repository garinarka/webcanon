# ADR 0001: Adopt a Modular Monorepo

- Status: Accepted
- Date: 2026-12-31
- Decision owners: WebCanon maintainers
- Supersedes: None

## Context

WebCanon is intended to maintain related engineering knowledge across languages, frameworks, libraries, databases, infrastructure, architecture patterns, and specialized application domains. The system also needs shared governance, quality assurance, project profiles, agent skills, and future tooling.

A repository split by every technology or domain would create cross-repository coordination costs and make it harder to apply consistent governance. A single unstructured repository, however, would make boundaries and ownership unclear.

## Decision

Use a **modular monorepo** with explicit knowledge and control-plane boundaries. Keep canonical knowledge, governance, profiles, agent-facing packages, tooling, and documentation logically separated within one repository.

The monorepo is the canonical source location. Agent Skills and future CLI packages may be distributed independently, but their generated or packaged content must remain traceable to canonical sources. The versioning policy across canonical modules, skills, and CLI packages (unified vs independent versioning) is intentionally deferred to a subsequent ADR once the module manifest schema is established.

## Rationale

- Shared governance and source rules can be applied consistently.
- Cross-module changes can be reviewed atomically.
- Profiles can reference multiple modules without coordinating external repositories.
- A single repository makes global validation and dependency mapping practical.
- Modular boundaries preserve the option to extract packages later if evidence justifies it.

## Consequences

### Positive

- One issue and change history for cross-cutting knowledge updates.
- Easier global link, schema, metadata, and consistency validation.
- Easier traceability from a packaged skill to its source module.

### Trade-offs

- Repository size and review complexity may grow.
- Ownership and validation boundaries must be explicit.
- A change to a shared contract may affect many modules.
- Large binary assets and duplicated generated content should be avoided.

## Guardrails

- Do not create empty directories solely to advertise future scope.
- Add modules when there is meaningful content and a defined responsibility.
- Keep agent-specific packaging separate from canonical knowledge.
- Use manifests and dependency references when their schema is established.
- Revisit the decision if repository scale or independent release needs create demonstrated friction.

## Alternatives considered

### Separate repository per technology

Rejected for the initial stage because it fragments governance and makes cross-technology profile composition harder.

### One flat knowledge repository

Rejected because it does not establish meaningful boundaries between knowledge domains, governance, profiles, and tooling.

### Monorepo with immediate package-per-module tooling

Deferred. The metadata schema, dependency model, and resolver behavior need to be designed before package automation is introduced.

## Revisit triggers

Reconsider this ADR if:
- repository size materially degrades tooling or contributor workflows;
- modules need independent access controls or incompatible release cycles;
- cross-module coordination becomes more costly than repository fragmentation;
- distribution requirements cannot be met cleanly from the monorepo.

## Related documents

- [WebCanon System Architecture](../architecture/system-architecture.md)
- [Knowledge Inheritance and Composition Model](../architecture/knowledge-inheritance.md)
- [ADR 0002: Keep Canonical Knowledge Independent from Agent Adapters](./0002-canonical-knowledge-and-agent-adapters.md)
- [WebCanon README](../../README.md)
