# Source Verification Policy

- Status: Proposed
- Maturity: `planned` (manual policy; automated checks pending)
- Scope: Source admission, minimum metadata, verification states, freshness cadence, and claim traceability
- Last reviewed: 2027-01-01

## 1. Purpose

This policy defines how sources are admitted and maintained. A resolving URL alone does not establish source identity, authority, applicability, or correctness.

## 2. Minimum source record

| Field | Requirement |
|---|---|
| Stable ID | Unique identifier within the registry |
| Title / publisher | Exact title and responsible publisher, owner, or author |
| Canonical URL | Official landing page or publication URL |
| Class / type | Authority class and source type |
| Version / edition | Exact version, edition, release, or `living`; otherwise `unknown` |
| Publication date / status | Publisher-stated date and current, draft, superseded, withdrawn, or unknown |
| Scope | Claims, technologies, versions, jurisdictions, and contexts supported |
| Access date | Date the source was actually checked |
| Verification state | candidate, verified, needs-review, or withdrawn |
| License / reuse note | Exact license/notice or `unknown` |
| Notes | Errata, limitations, successor links, and caveats |

Unknown values must be explicit; never fabricate them.

## 3. Verification procedure

Before marking a source `verified`:

1. Open the canonical publisher or rights-holder page.
2. Confirm identity, title, publisher, URL, version, and publication status.
3. Check supersession, deprecation, errata, release notes, and advisories where relevant.
4. Identify exact scope and claim types it can support.
5. Assess applicability to the target technology version and context.
6. Record access date, limitations, and reuse information separately from technical authority.
7. Link the source to the relevant knowledge module and claim or requirement.

A verified record means its metadata and stated applicability were checked; it does not mean every statement has been independently validated.

## 4. Verification states

| State | Meaning | Permitted use |
|---|---|---|
| `candidate` | Discovered but not checked | Research lead only; not sole support for substantive guidance |
| `verified` | Identity, status, version, scope, and access date checked | Supports claims within recorded applicability |
| `needs-review` | Previously checked, but a trigger suggests staleness or changed applicability | Avoid for new high-impact guidance until reviewed |
| `withdrawn` | Withdrawn, invalid, inaccessible without reliable archive, or unsuitable | Historical context only with warning |

Source verification is separate from knowledge maturity and implementation evidence. Although `verified` and `needs-review` also appear in [WebCanon README](../README.md)'s knowledge-module maturity vocabulary, they track separate dimensions (source metadata and applicability verification vs knowledge-module maturity) and must be recorded in distinct fields.

## 5. Review triggers and suggested cadence

Recheck on new releases, supersession, errata, advisories, broken or materially redirected links, end-of-life, material implementation failures, or changed rights notices.

| Volatility | Suggested maximum interval |
|---|---:|
| Fast-moving framework, library, platform, security guidance | 90 days |
| Language/runtime and database documentation | 180 days |
| Stable standards and specifications | 365 days plus event-driven checks |
| Research and benchmark claims | 365 days or before use in a different context |
| Licensing/legal notices | Before reuse and whenever terms may have changed |

These are operational defaults, not guarantees. High-risk claims may need shorter intervals. When a review trigger fires or the suggested maximum interval elapses without re-verification, transition the source record from `verified` to `needs-review` until it is rechecked.

## 6. Version and status rules

- Record the version actually checked, not just the version linked by a landing page.
- Distinguish living standards from dated snapshots and drafts from final publications.
- Preserve superseded records and link successors; do not silently rewrite history.
- Unknown project versions require explicit unknown applicability, not guessed compatibility.

## 7. Claim traceability

Substantive guidance should identify the claim, source ID, exact section/clause where possible, source version and state, applicability, WebCanon interpretation, and a verification method where relevant. Prefer original summaries and links over copying source text.

## 8. Automation boundaries

Future tooling may check URL availability, metadata shape, dates, and known version identifiers. It cannot reliably decide authority, legal applicability, semantic correctness, or whether a source supports a claim. Those require human review.

## 9. Related documents

- [Source authority matrix](./source-authority-matrix.md)
- [Conflict resolution policy](./conflict-resolution-policy.md)
- [Licensing and reuse policy](./licensing-policy.md)
- [Curated source registry](../sources/registry.md)
- [ADR 0003: Establish Source Governance and Provenance](../docs/decisions/0003-source-governance-and-provenance.md)
