# Conflict Resolution Policy

- Status: Proposed
- Maturity: `planned` (process documented; resolver not implemented)
- Last reviewed: 2027-01-01

## 1. Purpose

This policy operationalizes conflict handling in the [Knowledge Inheritance and Composition Model](../docs/architecture/knowledge-inheritance.md), covering external-source disagreements and conflicts between peer modules.

## 2. Conflict categories

- **Source:** external sources appear to prescribe incompatible behavior.
- **Version:** guidance differs by technology or source version.
- **Vertical:** inherited and specialized modules disagree.
- **Peer:** same-level dimensions disagree (framework vs ORM, database vs infrastructure, accessibility vs design system).
- **Scope:** claims are valid in different contexts but applicability is omitted.
- **Policy:** a proposal conflicts with legal, safety, security, licensing, or WebCanon governance constraints.

## 3. Resolution workflow

1. Capture competing claims, sources, versions, modules, and affected decision.
2. Normalize each claim, including assumptions and scope.
3. Check version, runtime, jurisdiction, deployment, and threat context.
4. Classify authority using the [Source Authority Matrix](./source-authority-matrix.md).
5. Identify legal, safety, security, licensing, and mandatory project constraints.
6. Compare source status, specificity, version match, errata, corroboration, and reproducible behavior.
7. Decide only when evidence is sufficient; otherwise preserve as unresolved.
8. Record rationale, alternatives, applicability, reviewer, date, and reconsideration triggers.
9. Propagate through reviewed changes; never silently overwrite one side.

## 4. Resolution rules

- Applicable legal obligations and explicit safety/security constraints cannot be weakened by a lower-level profile.
- Distinguish requirements from recommendations, examples, defaults, and optional practices.
- Project constraints may narrow permitted choices or reject optional guidance, but cannot waive applicable law.
- Version-matched official documentation is preferred for product behavior; newer docs for another major version are not automatically controlling.
- Specific guidance may specialize general guidance only within its scope.
- Vertical inheritance does not automatically outrank peer modules.
- Peer conflicts require scope, authority, version, and project architecture analysis; record project-specific choices in the profile.
- Do not generalize a local workaround without broader evidence.
- Unknown reuse rights are not resolved by technical convenience; do not copy or adapt the material.

## 5. Outcomes

| Outcome | Meaning |
|---|---|
| `resolved-by-scope` | Claims apply to different contexts |
| `resolved-by-version` | Claims apply to different versions |
| `resolved-by-authority` | One source has clear authority for the claim |
| `resolved-by-specificity` | Scoped rule validly specializes general guidance |
| `resolved-by-project-decision` | Project chooses among permitted options with rationale |
| `unresolved` | Evidence insufficient or constraints incompatible |
| `not-a-conflict` | Apparent conflict came from missing context or misreading |

## 6. Blocking and escalation

An unresolved conflict blocks implementation only when it materially affects correctness, safety, security, legal obligations, licensing, data integrity, or acceptance criteria. Otherwise, a safe in-scope implementation may proceed with an explicit assumption and recorded risk.

Escalation should state the decision needed and why evidence is insufficient. Do not ask users to adjudicate conflicts that authoritative research can resolve.

## 7. Future conflict record

Capture stable ID, date, affected modules/profile, competing claims and exact sources, versions/status, conflict category, impact, outcome or unresolved reason, rationale, reviewer, affected guidance, and review triggers. The schema is deferred until module metadata is designed.

## 8. Related documents

- [Knowledge Inheritance and Composition Model](../docs/architecture/knowledge-inheritance.md)
- [Source authority matrix](./source-authority-matrix.md)
- [Source verification policy](./source-verification-policy.md)
