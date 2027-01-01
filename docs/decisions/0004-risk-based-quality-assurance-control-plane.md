# ADR 0004: Establish a Risk-Based Quality Assurance Control Plane

- Status: Accepted
- Date: 2027-01-02
- Decision owners: WebCanon maintainers
- Supersedes: None

## Context

WebCanon's architecture and source governance establish how knowledge is organized and which evidence may support engineering guidance. They do not yet define how project requirements connect to implementation, verification, release decisions, and bounded quality claims.

Without an explicit assurance model, agents may treat documentation, citations, or passing individual checks as proof of overall quality. A universal checklist would also impose disproportionate cost on low-risk projects while potentially omitting domain-specific controls for high-impact systems.

## Decision

Establish a QA Control Plane with five coordinated policy areas:

1. Quality model and standard selection.
2. Requirements and acceptance-criteria traceability.
3. Verification evidence quality, provenance, validity, and revalidation.
4. Risk-based assurance tiers and quality-gate outcomes.
5. Bounded compliance and quality claims.

Assurance depth is selected from project context, impact, exposure, assets, threats, change characteristics, uncertainty, and operational criticality. A small set of explicit criteria and evidence is preferred over a universal checklist or unvalidated numeric score.

## Rationale

- Connects stakeholder intent to implementation and verification.
- Makes evidence scope, provenance, limitations, and freshness inspectable.
- Prevents citations and isolated test results from becoming broad compliance claims.
- Scales assurance activity to risk without treating legal or safety obligations as optional.
- Gives future agents a consistent decision vocabulary.

## Consequences

### Positive

- Clear separation between documented, implemented, tested, verified, assessed-against, conforms-within-scope, and certified claims.
- Explicit gate outcomes and blocking conditions.
- Traceability supports change impact and auditability.
- A reusable model can be adapted to different web project domains.

### Trade-offs

- Evidence collection and maintenance add work.
- Risk assessment requires human judgment and domain knowledge.
- Some assessments require specialist tools or independent reviewers.
- The initial model is policy-only and cannot enforce itself.

## Guardrails

- A passing check only supports the behavior and scope it actually tests.
- No evidence means not assessed, not pass.
- Aggregate coverage or scores must not conceal critical failures.
- Applicable legal, contractual, safety, and security obligations cannot be waived by a project tier.
- Automated tools cannot make unsupported semantic or legal conclusions.
- No universal risk score is introduced without a validated model.

## Alternatives considered

### One mandatory checklist for every project

Rejected because project contexts and consequences differ; the approach is both wasteful for simple projects and insufficiently tailored for high-impact systems.

### A single numeric quality score

Rejected because a weighted average can conceal critical failures and imply precision unsupported by the available evidence.

### Standards citation as proof of compliance

Rejected because a citation does not show that the relevant requirements were implemented, assessed, or met.

### Automated scanner output as a complete assessment

Rejected because tools have coverage limits, false positives, false negatives, and context-dependent results.

## Implementation scope

This decision establishes documentation and record expectations. It does not implement automated test execution, risk scoring, evidence storage, compliance dashboards, audit automation, or certification. Future implementation must be separately designed, validated, and documented.

## Revisit triggers

Revisit this ADR if practical project assessments show that tiers are ambiguous, evidence records are too costly, domain-specific profiles need different gate semantics, or automation introduces validated improvements without weakening claim integrity.

## Related documents

- [QA Control Plane](../../quality-assurance/README.md)
- [Quality model and standard selection](../../quality-assurance/quality-model-and-standard-selection.md)
- [Requirements traceability](../../quality-assurance/requirements-traceability.md)
- [Verification evidence policy](../../quality-assurance/verification-evidence-policy.md)
- [Risk-based quality gates](../../quality-assurance/risk-based-quality-gates.md)
- [Compliance claims policy](../../quality-assurance/compliance-claims-policy.md)
- [Source registry](../../sources/registry.md)
- [System architecture](../architecture/system-architecture.md)
- [AI Agent Execution Lifecycle](../workflows/agent-execution-lifecycle.md)
- [ADR 0003: Establish Source Governance and Provenance](./0003-source-governance-and-provenance.md)
