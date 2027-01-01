# Risk-Based Quality Gates

- Status: Proposed
- Maturity: `planned` (policy baseline documented; gate automation pending)
- Scope: Risk context assessment, T1-T4 assurance tiers, gate lifecycle, outcomes, and exception controls
- Last reviewed: 2027-01-02

## 1. Purpose

Quality gates define the minimum evidence and decision conditions required before a change or release proceeds. Gate depth is selected from impact and risk, not from project size, developer confidence, or a single numeric score.

A gate is a decision aid with explicit scope and accountable ownership. It is not a certification.

## 2. Assess risk context

Consider at least:

- Harm and impact: safety, financial, operational, legal, privacy, security, and reputational.
- Exposure: public internet, internal network, privileged users, third-party integrations.
- Assets and data: sensitivity, volume, retention, integrity, and availability needs.
- Threats and abuse: attacker capability, incentives, trust boundaries, and misuse cases.
- Change characteristics: blast radius, complexity, novelty, reversibility, and rollback options.
- Uncertainty: incomplete requirements, weak evidence, unknown dependencies, and untested environments.
- Operational criticality: recovery needs, service dependencies, and consequences of downtime.

Do not multiply ordinal labels into a pseudo-precise risk score unless a calibrated method and decision thresholds have been validated. Document rationale and uncertainty.

## 3. Assurance tiers

Tiers describe the expected depth of assurance, not the acceptability of violating obligations.

| Tier | Typical context | Minimum assurance expectations |
|---|---|---|
| T1 — Basic | Static informational site or low-impact prototype with no sensitive data or privileged actions | Clear scope and acceptance criteria; review of changed content/code; relevant smoke checks; basic accessibility and responsive review; dependency and secret checks appropriate to stack |
| T2 — Standard | Typical business web app with user accounts, forms, stored data, or integrations | T1 plus role/permission tests; input validation and error handling tests; automated unit/integration tests for critical flows; dependency and configuration review; backup/data migration checks where applicable; security and accessibility checks targeted to features |
| T3 — High | Sensitive personal/financial data, payments, multi-tenant boundaries, significant public exposure, or high business impact | T2 plus documented threat model; security requirements mapped to selected OWASP ASVS controls; authorization and tenant-isolation tests; abuse-case testing; stronger dependency/supply-chain review; performance and resilience tests for critical paths; independent review of high-risk changes; operational recovery plan |
| T4 — Critical | Safety-impacting, essential service, high-consequence infrastructure, or severe regulatory/contractual obligations | T3 plus domain-specific assurance, formal risk acceptance authority, independent verification as appropriate, validated recovery and incident exercises, strict change control, continuous monitoring, and specialist/legal/regulatory review where required |

These are starting profiles. Project context may require a higher tier or additional controls. No tier exempts applicable law, contract, security obligations, or safety constraints. AI coding agents must not unilaterally downgrade a project's assurance tier; tier selection and downward adjustments require confirmation from an accountable human owner.

## 4. Gate lifecycle

1. **Scope gate:** define change, target environment, requirements, exclusions, and owners.
2. **Risk gate:** assess impact, exposure, data, threats, reversibility, and uncertainty; select assurance tier.
3. **Design gate:** review architecture, data flows, trust boundaries, failure modes, and relevant quality requirements proportionately.
4. **Implementation gate:** apply coding, review, secure-development, accessibility, and change-control practices relevant to scope.
5. **Verification gate:** execute planned checks and link results to requirements; investigate failures and inconclusive results.
6. **Release gate:** evaluate unresolved findings, rollback/recovery readiness, monitoring, and approvals.
7. **Post-release gate:** monitor outcomes, incidents, defects, and assumptions; feed validated lessons into future planning.

A static website may combine several gates into one review. A high-risk service may require separate approvals and independent evidence.

## 5. Gate outcomes

| Outcome | Meaning | Decision |
|---|---|---|
| `pass` | All applicable mandatory criteria are met with valid evidence | Proceed within assessed scope |
| `conditional-pass` | Only non-blocking findings remain with explicit mitigation, owner, due date, and expiry/review point | Proceed only within documented conditions |
| `fail` | One or more blocking criteria failed | Do not proceed until resolved or formally re-scoped |
| `blocked` | Required input, environment, or evidence is unavailable | No positive quality claim; resolve blocker |
| `not-assessed` | Gate was not performed | No positive quality claim |

A critical security, safety, data-integrity, legal, or release-control failure cannot be converted to conditional pass by convenience. `inconclusive` or `rejected` evidence for a mandatory control cannot produce `pass` or `conditional-pass`; treat it as `blocked` (or `fail` if a defect is confirmed) until valid evidence is obtained. Any exception must be authorized by the proper accountable authority, legally permissible, time-bounded where possible, and supported by compensating controls. If the obligation cannot be waived, the change remains blocked.

## 6. Blocking conditions

Examples include:

- Unresolved critical/high-impact vulnerability affecting the release scope.
- Broken authorization boundary or cross-tenant data exposure.
- Data loss/corruption risk without an acceptable recovery path.
- Required accessibility or legal acceptance criterion demonstrably unmet.
- Failed critical business flow or data migration.
- Missing, stale, inconclusive, or rejected evidence for a mandatory control.
- No viable rollback/recovery for a change whose failure has unacceptable impact.
- Unresolved conflict that changes a material safety, security, or legal decision.

Severity labels must be defined by the project or adopted vulnerability taxonomy; do not assume all scanners use comparable scales.

## 7. Gate record

Record gate ID, project/change/release, scope, selected tier and rationale, applicable requirements, checks and versions, evidence links, findings, exceptions, residual risks, outcome, decision owner, date, and re-evaluation triggers.

## 8. Waivers and exceptions

For each permitted exception, record the exact criterion, why it is not met, impact, compensating control, approver with authority, affected scope, expiry/review date, and closure evidence. Exceptions cannot waive law or obligations that are not legally waivable. Do not use a blanket waiver for unknown future changes. AI coding agents must never self-approve exceptions, waivers, or risk acceptance; only a human owner with documented authority may authorize permitted exceptions.

## 9. Related documents

- [QA Control Plane](./README.md)
- [Quality model and standard selection](./quality-model-and-standard-selection.md)
- [Requirements traceability](./requirements-traceability.md)
- [Verification evidence policy](./verification-evidence-policy.md)
- [Compliance claims policy](./compliance-claims-policy.md)
- [Conflict resolution policy](../governance/conflict-resolution-policy.md)
- [ADR 0004](../docs/decisions/0004-risk-based-quality-assurance-control-plane.md)
