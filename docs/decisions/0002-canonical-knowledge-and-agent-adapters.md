# ADR 0002: Keep Canonical Knowledge Independent from Agent Adapters

- Status: Accepted
- Date: 2026-12-31
- Decision owners: WebCanon maintainers
- Supersedes: None

## Context

AI coding agents expose different instruction discovery mechanisms, skill formats, context-loading behavior, and installation workflows. Binding engineering knowledge directly to one agent's file layout would make the knowledge harder to reuse and maintain.

## Decision

Maintain a canonical, agent-neutral knowledge base. Treat root agent instructions, generated instruction files, Agent Skills, and future integrations as adapters that expose relevant knowledge to specific agents.

The canonical knowledge base is the source of truth. Adapters may summarize, reference, package, or transform knowledge, but must not silently become competing sources of truth. This includes open cross-agent packaging formats such as the Agent Skills `SKILL.md` format, which serve as distribution and adapter layers rather than the canonical source because canonical knowledge requires governance, version-range, conflict, and evidence metadata beyond adapter frontmatter.

## Rationale

- Reduces coupling to any single AI coding agent.
- Allows the same reviewed knowledge to be exposed through multiple interfaces.
- Makes provenance and versioning easier to track.
- Supports future changes in agent standards without rewriting core knowledge.

## Consequences

### Positive

- Single reviewed source of truth without per-agent duplication.
- New agent adapters can be added without rewriting canonical modules.
- Centralized, auditable governance, version, and provenance metadata.

### Trade-offs

- Adapter compatibility must be tested per supported agent.
- Packaging must preserve source provenance and version information.
- Generated artifacts may need synchronization and validation against drift.
- Agent-specific limitations must be documented rather than hidden behind claims of universal compatibility.

## Guardrails

- Do not assume all agents interpret instruction files or skills identically.
- Do not claim compatibility without testing the relevant agent and workflow.
- Do not execute arbitrary package scripts simply because a skill is installed.
- Keep adapter-specific instructions concise and link to canonical modules where supported.
- Do not edit generated or packaged adapter artifacts as the primary way to change engineering guidance; update canonical modules first and regenerate or sync adapters.

## Alternatives considered

### Make an agent skill format the canonical knowledge format

Rejected because it couples all knowledge authoring and governance to one integration or packaging interface (whether vendor-specific or an open skill format).

### Maintain separate independent knowledge bases for each agent

Rejected because it creates duplicated content and risks inconsistent guidance.

## Revisit triggers

Reconsider if agent-neutral canonical content cannot be represented safely or usefully through the available adapter formats, or if a supported agent requires a materially different knowledge model.

## Related documents

- [WebCanon System Architecture](../architecture/system-architecture.md)
- [Knowledge Inheritance and Composition Model](../architecture/knowledge-inheritance.md)
- [AI Agent Execution Lifecycle](../workflows/agent-execution-lifecycle.md)
- [ADR 0001: Adopt a Modular Monorepo](./0001-modular-monorepo.md)
- [WebCanon README](../../README.md)
