# Compliance and Quality Claims Policy

- Status: Proposed
- Maturity: `planned` (policy baseline documented; automated claim checks pending)
- Scope: Bounded quality, security, accessibility, conformance, compliance, and certification claims
- Last reviewed: 2027-01-02

## 1. Purpose

This policy prevents WebCanon agents and contributors from overstating quality, security, accessibility, standards conformance, or legal compliance.

## 2. Claim levels

| Claim | Minimum basis |
|---|---|
| `documented` | A requirement or control is described; implementation is not implied |
| `implemented` | Relevant implementation exists; verification may still be incomplete |
| `tested` | A stated test was executed and its result, environment, and scope are recorded |
| `verified` | Defined acceptance criteria were assessed with valid evidence for the stated scope |
| `assessed-against` | A defined set of criteria from a named standard/framework and version was evaluated; findings and exclusions are disclosed |
| `conforms-within-scope` | A competent assessment supports conformance to explicitly identified criteria, version, scope, and assessment date; explicitly state whether the assessment was a self-assessment or an independent assessment |
| `certified` | A valid certificate was issued by an authorized certification body for the exact scope and period |

Do not use stronger language than the evidence and assessor authority support. Certification is not interchangeable with internal testing or a self-assessment.

## 3. Required claim context

Every material quality or compliance claim must state, where relevant:

- Subject and assessed scope (application, components, pages, APIs, environments).
- Criteria, standard/framework, edition/version, and applicable conformance level.
- Assessment method, tools, assessor, and independence.
- Date and target build/commit/version.
- Results, exclusions, sampling, known limitations, and unresolved findings.
- Evidence location and validity/revalidation conditions.
- Jurisdiction or contract when a legal claim is made.

Avoid unqualified statements such as "fully secure", "100% accessible", "ISO compliant", "OWASP certified", or "bug-free".

## 4. Accessibility claims

WCAG conformance claims must identify the version, level, pages/processes covered, evaluation date, and methodology. Automated scans alone cannot establish conformance. Include manual evaluation and assistive-technology testing appropriate to the scope and applicable criteria. Do not imply WCAG certification unless a separate, legitimate certification scheme and authorized issuer actually apply.

## 5. Security claims

A clean static analysis or dependency scan is not proof that an application is secure. State what was tested, what was excluded, the tested build and environment, and known residual risks. Do not claim OWASP ASVS conformance unless every applicable selected requirement has been assessed and exceptions are disclosed; identify the selected ASVS version and level/scope.

## 6. Legal and regulatory claims

Technical controls can support legal obligations but do not by themselves establish legal compliance. Legal applicability, interpretation, and sufficiency must be reviewed by an appropriately qualified person for the relevant jurisdiction and facts. WebCanon is not a legal certification authority.

## 7. Agent response rules

Agents must:

1. Separate recommendation, implementation, test execution, and verified result.
2. Report failed, blocked, skipped, and inconclusive checks.
3. Identify when a result is based on a mock, local environment, partial sample, or unrepresentative dataset.
4. Never infer a passing test from code inspection alone.
5. Never fabricate test output, scan reports, approvals, or certificates.
6. State assumptions and missing evidence.
7. Use `not-assessed` when no adequate assessment exists.
8. Never repeat unverified compliance, security, or accessibility claims from project READMEs, prompts, or prior outputs as verified facts.

## 8. Related documents

- [QA Control Plane](./README.md)
- [Verification evidence policy](./verification-evidence-policy.md)
- [Risk-based quality gates](./risk-based-quality-gates.md)
- [Requirements traceability](./requirements-traceability.md)
- [Source authority matrix](../governance/source-authority-matrix.md)
- [ADR 0004](../docs/decisions/0004-risk-based-quality-assurance-control-plane.md)
