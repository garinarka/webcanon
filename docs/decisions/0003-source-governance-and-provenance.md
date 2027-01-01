# ADR 0003: Establish Source Governance and Provenance

- Status: Accepted
- Date: 2027-01-01
- Decision owners: WebCanon maintainers
- Supersedes: None

## Context

WebCanon's value depends on trustworthy, version-applicable guidance. A list of links is insufficient: sources differ in authority, status, version, scope, and reuse permissions. Conflicting guidance must be explainable, and provenance must survive composition and future agent packaging.

The architecture baseline deferred source authority, verification, conflict resolution, and licensing policies to governance work.

## Decision

Adopt a claim-scoped source governance model consisting of:

1. An authority matrix that evaluates sources according to claim type.
2. A verification procedure and explicit source states.
3. A curated registry with stable IDs, version/status metadata, applicability, access dates, and reuse notes.
4. A conflict-resolution process that records evidence, rationale, and unresolved outcomes.
5. A licensing and reuse policy that separates technical authority from permission to reproduce or adapt material.

Prefer primary sources for claims within their remit. Authority is not a universal publisher ranking, and recency alone does not determine precedence.

## Rationale

- Source quality becomes inspectable rather than implicit.
- Version and scope mismatches are less likely to remain hidden.
- Conflicts can be resolved or escalated without silent assumptions.
- Provenance can be preserved across profiles and agent adapters.
- Licensing uncertainty becomes an explicit reuse constraint.

## Consequences

### Positive

- Consistent basis for reviewing sources.
- Clear distinction between source verification, knowledge maturity, and implementation evidence.
- Explicit handling of superseded, draft, and version-specific sources.
- Reduced risk of copying material without sufficient permission.

### Trade-offs

- Manual verification and metadata maintenance add contributor overhead.
- Some standards may be expensive or difficult to access in full.
- A curated registry cannot guarantee freshness without event-driven review and future automation.
- Human judgment remains necessary for authority, applicability, legal interpretation, and conflict resolution.

## Guardrails

- Do not use search ranking or AI-generated answers as source authority.
- Do not treat citations as proof of implementation compliance.
- Do not claim a source is current without checking status and version.
- Do not copy or adapt material when permission is unknown.
- Do not reproduce paywalled normative standards.
- Do not mark metadata verified solely because a URL resolves.
- Do not let automated link checks decide semantic authority or legal permission.

## Alternatives considered

### Simple link list

Rejected because it omits authority, version, applicability, status, and reuse constraints.

### Universal publisher hierarchy

Rejected because authority depends on claim type; standards bodies and framework maintainers have different remits.

### Newest source always wins

Rejected because a newer source may be a draft, apply to another major version, or lack authority for the claim.

### Unrecorded agent judgment

Rejected because it is difficult to audit and encourages unsupported assumptions.

## Implementation scope

This ADR establishes policies and an initial manually curated registry. It does not implement a machine-readable schema, crawler, freshness monitor, conflict resolver, legal review process, or license compatibility engine. These require separate design and validation.

## Revisit triggers

Reconsider this ADR if:
- claim-scoped authority classes prove consistently ambiguous or unworkable in practice;
- manual registry maintenance creates sustained contributor bottlenecks before schema and tooling are introduced;
- future machine-readable metadata schemas or resolver designs require a materially different provenance, conflict-record, or verification-state model;
- legal or licensing governance requires formal compliance tooling or external review workflows beyond this baseline.

## Related documents

- [Governance overview](../../governance/README.md)
- [Source authority matrix](../../governance/source-authority-matrix.md)
- [Source verification policy](../../governance/source-verification-policy.md)
- [Conflict resolution policy](../../governance/conflict-resolution-policy.md)
- [Licensing and reuse policy](../../governance/licensing-policy.md)
- [Curated source registry](../../sources/registry.md)
- [WebCanon System Architecture](../architecture/system-architecture.md)
- [Knowledge Inheritance and Composition Model](../architecture/knowledge-inheritance.md)
- [ADR 0001: Adopt a Modular Monorepo](./0001-modular-monorepo.md)
- [ADR 0002: Keep Canonical Knowledge Independent from Agent Adapters](./0002-canonical-knowledge-and-agent-adapters.md)
