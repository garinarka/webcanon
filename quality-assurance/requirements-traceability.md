# Requirements Traceability

- Status: Proposed
- Maturity: `planned` (policy baseline documented; traceability tooling pending)
- Scope: Bidirectional traceability from stakeholder needs through release decisions
- Last reviewed: 2027-01-02

## 1. Purpose

Traceability connects why a system exists to what is built and how it is verified. It helps detect missing implementation, untested requirements, unjustified scope, and unsupported quality claims.

## 2. Traceability chain

```mermaid
flowchart LR
    Need[Stakeholder need] --> Req[Requirement / constraint]
    Req --> Criterion[Acceptance criterion]
    Req -.-> Attribute[Quality attribute / risk]
    Attribute -.-> Verify[Verification method]
    Criterion --> Design[Architecture / design decision]
    Design --> Impl[Implementation component]
    Criterion --> Verify
    Impl --> Verify
    Verify --> Evidence[Evidence and result]
    Evidence --> Decision[Gate / release decision]
```

Not every requirement needs a unique architecture decision or component. The links should reflect actual dependencies rather than force artificial one-to-one mappings, and must be traversable bidirectionally (forward for coverage and verification planning; backward for justification and change-impact analysis).

## 3. Minimum requirement record

| Field | Description |
|---|---|
| ID | Stable, unique identifier |
| Statement | One clear, bounded requirement or constraint |
| Type | Functional, quality, interface, data, security, accessibility, operational, legal, or other |
| Rationale / source | Stakeholder need, contract, law, standard, risk, or design decision |
| Applicability | Product, component, role, environment, jurisdiction, and version |
| Priority / risk | Importance and impact if unmet |
| Acceptance criteria | Observable, testable conditions |
| Owner | Accountable decision-maker |
| Verification method | Inspection, analysis, test, demonstration, or other justified method |
| Implementation links | Relevant design decisions, components, changes, or work items |
| Evidence links | Test run, report, observation, artifact, or assessment record |
| Status | Controlled state and explanation |

A source reference must identify the exact source version and section or clause where possible. For legal requirements, record the applicable jurisdiction and interpretation owner.

## 4. Requirement quality

A useful requirement is necessary, clear, singular where practical, feasible, consistent, bounded, verifiable, and traceable. Avoid vague terms such as "fast", "secure", "easy", or "modern" unless they are defined through measurable or observable acceptance criteria.

Example:

- Weak: "The booking page must be fast."
- Better: "For the agreed production-like test profile, the booking search endpoint must meet the response-time target defined in the service-level objective at the specified load and percentile."

The actual target, percentile, load profile, and measurement environment must be agreed for the project; WebCanon must not invent them.

## 5. Coverage and change impact

Review traceability in both directions:

- Forward: every in-scope requirement has an acceptance criterion, implementation disposition, and verification plan.
- Backward: every high-impact implementation or test has a requirement, risk, defect, or approved technical rationale.
- Change impact: changes to requirements, architecture, dependencies, threat model, or deployment context identify affected tests and evidence for revalidation.

Useful coverage states:

- `covered`: required links and evidence exist and are valid for scope.
- `partially-covered`: one or more links or verification activities are incomplete.
- `uncovered`: no adequate implementation or verification path exists.
- `not-applicable`: applicability was reviewed and rationale recorded.
- `needs-revalidation`: changed context may invalidate previous evidence.

Coverage percentage is a navigation aid only. It must not be used alone as a quality score or release criterion.

## 6. Handling changes and exceptions

When a requirement changes, preserve its history and identify impacted design, code, tests, and evidence. Do not silently rewrite a requirement after a failed test to make the test appear to pass.

A requirement may be removed or re-scoped only by an authorized owner with a recorded rationale and assessment of downstream effects. Applicable legal, contractual, safety, and security obligations cannot be waived by an ordinary project-level preference.

## 7. Related documents

- [QA Control Plane](./README.md)
- [Quality model and standard selection](./quality-model-and-standard-selection.md)
- [Verification evidence policy](./verification-evidence-policy.md)
- [Risk-based quality gates](./risk-based-quality-gates.md)
- [Compliance claims policy](./compliance-claims-policy.md)
- [ADR 0004](../docs/decisions/0004-risk-based-quality-assurance-control-plane.md)
