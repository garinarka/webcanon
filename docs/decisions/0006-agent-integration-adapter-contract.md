# ADR 0006: Establish Repository Agent Integration Adapters

- Status: Proposed
- Date: 2027-01-02
- Decision owners: WebCanon maintainers
- Supersedes: None

## Context

WebCanon's canonical knowledge base is agent-neutral, but coding agents discover repository instructions through different filenames, scopes, import mechanisms, and product-specific precedence rules. A single agent-specific file cannot be assumed to work across all tools.

ADR 0002 requires agent-facing instructions and skills to remain adapters over canonical knowledge. The repository needs an initial practical integration surface without prematurely implementing Agent Skills packages, a profile resolver, or a distribution CLI.

## Decision

Establish a small set of repository instruction adapters:

- Root `AGENTS.md` is the canonical repository working-agreement document for agents that support the AGENTS.md convention.
- Root `GEMINI.md` is a Gemini CLI adapter that imports the shared `AGENTS.md` content using Gemini CLI's documented `@file` mechanism.
- `.github/copilot-instructions.md` is a concise GitHub Copilot repository-wide adapter and points to the canonical repository guidance.

Document the discovery and compatibility behavior in `docs/agent-integration/`. Keep compatibility claims scoped to official documentation and separately label runtime-tested behavior.

## Rationale

- Provides a practical repository integration for the current Codex, Gemini CLI, and GitHub Copilot surfaces.
- Minimizes duplicated instruction content.
- Preserves agent-specific discovery mechanisms instead of inventing a universal loader.
- Keeps canonical engineering knowledge separate from repository working agreements and agent adapters.
- Defers packaging and distribution concerns to their own phases.

## Consequences

### Positive

- Supported agents have a documented path to repository-specific context.
- Shared working agreements have one primary owner.
- Discovery differences and feature-specific limitations are explicit.
- Future adapters can be added without rewriting canonical engineering modules.

### Trade-offs

- Adapter files must be maintained as agent products evolve.
- Documentation support does not prove runtime loading or model adherence.
- Some agent surfaces may require configuration or additional integration work.
- Manual drift review remains necessary until deterministic validation tooling exists.
- Coexisting root adapters (`AGENTS.md`, `GEMINI.md`, `.github/copilot-instructions.md`) can be loaded simultaneously by surfaces that recognize multiple filenames (such as some GitHub Copilot surfaces), adding modest context overhead and requiring non-contradictory wording.

## Guardrails

- Do not duplicate canonical engineering guidance in adapters.
- Do not claim universal agent compatibility.
- Do not claim runtime testing unless the exact product version, surface, fixture, and observed result are recorded.
- Do not use an adapter as a replacement for tool permissions, sandboxing, CI, branch protection, or human approval.
- Do not add Agent Skills packages, installer configuration, or custom CLI behavior as part of this decision.
- Revisit the adapter set when official agent discovery behavior changes or a new agent is deliberately supported.

## Alternatives considered

### Use only AGENTS.md for all agents

Rejected as a universal assumption because agents have different default filenames and may not discover AGENTS.md without configuration.

### Duplicate the full instruction set into every agent file

Rejected because copies drift and create competing sources of truth.

### Introduce Agent Skills immediately

Deferred to the dedicated packaging phase. Skills provide reusable task capabilities, not a universal replacement for repository-level working agreements.

### Use symlinks or build-time generation for adapters

Rejected or deferred: symlinks behave inconsistently across Windows, Git settings, web UIs, and agent file loaders, and `.github/copilot-instructions.md` lives in a subdirectory requiring different relative link paths. Build-time generation is premature before runtime compatibility testing and tooling phases define requirements.

## Revisit triggers

Revisit when:
- a supported agent changes its instruction discovery behavior;
- a runtime compatibility test exposes a material gap;
- the number of adapters creates meaningful maintenance overhead;
- Agent Skills packaging defines a new shared distribution surface.

## Related documents

- [ADR 0002: Keep canonical knowledge independent from agent adapters](./0002-canonical-knowledge-and-agent-adapters.md)
- [Agent Integration](../agent-integration/README.md)
- [Agent adapter contract](../agent-integration/adapter-contract.md)
- [Agent compatibility matrix](../agent-integration/compatibility-matrix.md)
- [Security and trust boundaries](../agent-integration/security-and-trust-boundaries.md)
- [System architecture](../architecture/system-architecture.md)
