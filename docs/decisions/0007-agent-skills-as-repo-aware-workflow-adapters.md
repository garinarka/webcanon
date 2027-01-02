# ADR 0007: Use Repository-Aware Agent Skills as Workflow Adapters

- Status: Proposed
- Date: 2027-01-02
- Decision owners: WebCanon maintainers
- Supersedes: None

## Context

WebCanon needs a reusable task activation layer for AI coding agents without binding canonical engineering knowledge to one agent-specific prompt format. The Agent Skills open format provides a portable directory-based skill contract with progressive disclosure.

A packaging choice is required: copy canonical knowledge into skill-local references, or keep skills as workflow adapters that locate canonical knowledge in the WebCanon repository. Copying content improves standalone portability but creates duplicated snapshots, freshness obligations, provenance requirements, and licensing questions. The repository does not yet have a deterministic generator, metadata schema, or drift checker.

## Decision

Adopt repository-aware workflow adapters for the initial Agent Skills package:
- Each skill provides focused activation metadata and a task workflow.
- Canonical engineering guidance remains in its existing knowledge modules.
- Skills refer to canonical documents by repository-root paths and require the WebCanon checkout in the active workspace.
- If the checkout or a referenced canonical document is unavailable, the skill must report the limitation rather than fabricate or silently reproduce guidance.
- The initial package contains no executable scripts, bundled canonical knowledge copies, or experimental allowed-tools declarations.
- Do not declare a skill license until the repository's licensing decision is settled.

## Rationale

- Preserves ADR 0002's canonical-knowledge/adapter separation.
- Avoids manual knowledge duplication and synchronization drift.
- Keeps the first implementation reviewable while the metadata schema, generator, and distribution model remain open.
- Makes the portability limitation explicit rather than implying standalone behavior.

## Consequences

### Positive
- One canonical owner remains responsible for engineering guidance.
- Skill instructions stay focused and relatively small.
- No copied standards or third-party documentation are redistributed in this phase.
- Skills can be reviewed against canonical documents in the same repository.

### Trade-offs
- Skills require the WebCanon checkout to be present in the active workspace.
- They are not self-contained knowledge bundles and are not yet suitable as standalone packages for arbitrary target repositories.
- Canonical path references must be maintained as the repository evolves.
- Repository-root canonical paths diverge from the Agent Skills specification's skill-root `references/` convention and will not resolve in standalone installs or clients that mount only the skill directory.
- Runtime activation and client compatibility remain untested.

## Alternatives considered

### Bundle copies of canonical knowledge in each skill

Deferred because it duplicates content before deterministic generation, provenance, freshness, and licensing controls exist.

### One monolithic skill containing all WebCanon guidance

Rejected because it defeats progressive disclosure and creates broad, overlapping activation triggers.

### Generate skill snapshots from canonical modules immediately

Deferred until the canonical metadata schema and deterministic packaging/validation tooling are designed.

## Guardrails

- Skills remain adapters, never canonical sources of truth.
- Keep task triggers specific and avoid excessive skill fragmentation.
- Do not add installer or CLI behavior in this decision.
- Do not claim standalone portability or runtime compatibility.
- Revisit this decision when generated snapshots, licensing, or distribution requirements are defined.

## Related documents

- [ADR 0002: Canonical knowledge and agent adapters](./0002-canonical-knowledge-and-agent-adapters.md)
- [ADR 0006: Establish repository agent integration adapters](./0006-agent-integration-adapter-contract.md)
- [Agent Skills packaging strategy](../agent-integration/skills-packaging.md)
- [Security and trust boundaries](../agent-integration/security-and-trust-boundaries.md)
- [Skills catalog](../../skills/README.md)
- [System architecture](../architecture/system-architecture.md)
