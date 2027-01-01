# Verification Evidence Policy

- Status: Proposed
- Maturity: `planned` (policy baseline documented; evidence storage and automation pending)
- Scope: Evidence quality criteria, provenance, validity states, findings, and revalidation
- Last reviewed: 2027-01-02

## 1. Purpose

Evidence supports a bounded conclusion about a requirement, control, or quality attribute. Evidence is not a decorative attachment: it must be relevant, authentic, interpretable, reproducible where practical, and valid for the assessed scope.

## 2. Evidence record

Capture the following fields where applicable:

| Field | Description |
|---|---|
| Evidence ID | Stable identifier |
| Requirement / control IDs | What the evidence is intended to verify |
| Claim | Exact bounded statement supported |
| Method | Test, inspection, analysis, demonstration, review, measurement, or audit |
| Artifact | Report, output, screenshot, trace, test result, configuration, or observation |
| Subject and version | Commit, build, dependency versions, environment, target component |
| Preconditions | Data, account roles, feature flags, configuration, and setup |
| Execution context | Date/time, runner, browser/device, OS, network, region, load, and relevant conditions |
| Result | Pass, fail, inconclusive, blocked, or not-run |
| Limitations | Coverage gaps, sampling, assumptions, tool limitations, and known false positives/negatives |
| Producer / reviewer | Who or what produced and reviewed the evidence |
| Integrity / provenance | Artifact location, immutable identifier or checksum where appropriate |
| Validity | Current, stale, invalidated, or unknown; include review triggers |

Do not collect sensitive production data unnecessarily. Redact secrets and personal data, control access, and follow project retention and privacy requirements.

## 3. Evidence quality

Assess:

- **Relevance:** does the method test the requirement or control actually claimed?
- **Scope:** are target versions, components, roles, and environments identified?
- **Authenticity:** can the artifact be linked to the stated run or reviewer?
- **Repeatability:** can another reviewer reproduce the result where feasible?
- **Completeness:** are setup, outcomes, failures, and limitations included?
- **Independence:** does the risk require independent review or a separate assessor?
- **Freshness:** has relevant code, configuration, dependency, threat, or environment changed since evidence was produced?

A passing unit test does not establish end-to-end behavior. A static scan does not prove absence of vulnerabilities. A screenshot does not prove keyboard accessibility. A clean dependency audit does not prove the application is secure.

## 4. Evidence state

| State | Meaning |
|---|---|
| `valid` | Relevant and current for the stated scope |
| `stale` | Previously valid, but context or age requires revalidation |
| `invalidated` | Known change or defect makes the evidence no longer applicable |
| `inconclusive` | Method or result cannot support a pass/fail conclusion |
| `rejected` | Evidence is irrelevant, unauthenticated, or materially flawed |

Requirement assessment state is separate: `pass`, `fail`, `blocked`, `not-assessed`, or `not-applicable`. Check-execution results (`not-run` and `inconclusive` in Section 2) must never be reported as a `pass` requirement state.

## 5. Revalidation triggers

Reassess evidence after relevant changes to source code, build artifacts, dependencies, runtime, infrastructure, permissions, data model, threat model, configuration, acceptance criteria, or test tooling. Periodic revalidation should follow project risk and operating obligations; there is no universal evidence expiry period.

## 6. Findings and defects

Record finding ID, severity and rationale, affected requirement/control, observed behavior, reproduction conditions, evidence, owner, disposition, remediation, retest result, and residual risk.

Do not close a finding solely because a ticket was marked done. Re-test the affected behavior or record why independent re-test is not possible.

## 7. Storage and retention

Store evidence in an access-controlled location appropriate to sensitivity and audit needs. Record immutable commit/build identifiers where feasible. Define retention and deletion according to law, contract, security, privacy, and operational needs; this policy does not invent a universal retention duration.

## 8. Related documents

- [QA Control Plane](./README.md)
- [Requirements traceability](./requirements-traceability.md)
- [Risk-based quality gates](./risk-based-quality-gates.md)
- [Compliance claims policy](./compliance-claims-policy.md)
- [AI Agent Execution Lifecycle](../docs/workflows/agent-execution-lifecycle.md)
- [ADR 0004](../docs/decisions/0004-risk-based-quality-assurance-control-plane.md)
