# Quality Assurance Control Plane

- Status: Proposed
- Maturity: `in-progress` (governance baseline documented; executable controls pending)
- Last reviewed: 2027-01-02

## Purpose

The Quality Assurance (QA) Control Plane connects project intent to engineering decisions and verifiable outcomes. It is a governance model for selecting assurance activities, tracking evidence, and making bounded quality claims. It is not a certification engine and does not itself inspect or guarantee a target application.

## Core workflow

```mermaid
flowchart TD
    Context[Project context and constraints] --> Req[Requirements and acceptance criteria]
    Req --> Risk[Risk and impact assessment]
    Risk --> Map[Map requirements to quality attributes and sources]
    Map --> Plan[Select proportionate verification methods]
    Plan --> Build[Implement and verify]
    Build --> Evidence[Collect evidence and findings]
    Evidence --> Gate[Evaluate quality gates]
    Gate --> Decision{Gate outcome}
    Decision -->|Pass| Release[Proceed within approved scope]
    Decision -->|Conditional pass| Mitigate[Record conditions and owners]
    Decision -->|Fail / blocked| Remediate[Fix or formally re-scope]
    Decision -->|Not assessed| Clarify[Do not claim verified]
    Mitigate --> Evidence
    Remediate --> Plan
    Evidence --> Trace[Update traceability record]
    Trace --> Gate
```

## Control areas

| Control | Responsibility |
|---|---|
| Quality model and standard selection | Choose applicable quality attributes and source references |
| Requirements traceability | Link intent, constraints, implementation, tests, and evidence |
| Verification evidence | Define acceptable evidence, provenance, freshness, and limitations |
| Risk-based quality gates | Scale assurance depth and release decisions to risk |
| Compliance claims | Bound claims to scope, criteria, evidence, and assessment date |

## Non-negotiable principles

1. A source citation is not implementation evidence.
2. A test passing is evidence only for the behavior, version, environment, and scope it actually exercised.
3. No evidence means `not-assessed`, not pass.
4. Averages and aggregate scores must not hide a failed critical requirement.
5. Applicable law, contract, safety, and security obligations are not waived by a low project risk label.
6. Assurance depth is proportional; the underlying obligation is not silently removed.
7. Findings, exceptions, assumptions, and residual risks remain visible.
8. Automation may collect and evaluate evidence, but must not invent evidence or make unsupported compliance claims.

## Status vocabulary

- `planned`: intended, not yet implemented.
- `in-progress`: being designed or implemented.
- `verified`: checked against stated criteria with recorded evidence and scope.
- `needs-review`: evidence or guidance may be stale or invalidated.
- `not-assessed`: no sufficient assessment exists.
- `not-applicable`: applicability was assessed and rationale recorded.

These are states, not quality grades.

## Implementation boundary

This phase establishes policy and record formats. It does not implement test runners, scanners, dashboards, evidence storage, automated risk scoring, certification, or continuous compliance monitoring. Those require later design and validation.

## Related documents

- [Quality model and standard selection](./quality-model-and-standard-selection.md)
- [Requirements traceability](./requirements-traceability.md)
- [Verification evidence policy](./verification-evidence-policy.md)
- [Risk-based quality gates](./risk-based-quality-gates.md)
- [Compliance claims policy](./compliance-claims-policy.md)
- [ADR 0004](../docs/decisions/0004-risk-based-quality-assurance-control-plane.md)
- [Source registry](../sources/registry.md)
