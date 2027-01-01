# Source Authority Matrix

- Status: Proposed
- Maturity: `planned` (policy defined; automated enforcement pending)
- Scope: Claim-scoped source authority classes, mapping, and precedence principles
- Last reviewed: 2027-01-01

## 1. Purpose

This matrix defines how WebCanon evaluates source authority. It is not a universal ranking of publishers. Authority depends on the claim, source role, version, and applicability. A standards body may be authoritative for a standard but not for a framework's undocumented runtime behavior; a vendor is authoritative for its own API but cannot override applicable law. **Authority class and normative force are separate:** a standard may be normative within its own specification without being legally mandatory for every project. Legal or contractual adoption, jurisdiction, and scope determine whether compliance is obligatory.

## 2. Authority classes

| Class | Source type | Appropriate use | Limitations |
|---|---|---|---|
| A — Normative authority | Applicable legislation, formally adopted standards, specifications, protocol RFCs, and other binding instruments | Normative requirements and behavior within scope | Verify jurisdiction, edition, status, errata, and whether mandatory or voluntary |
| B — Primary issuing / implementation authority | Official publications and documentation from the responsible standards body, government publisher, vendor, or service owner; release notes and advisories | Authoritative publisher information, product-specific behavior, supported APIs, compatibility, and configuration | Does not establish universal engineering rules or legal compliance |
| C — Maintainer / project authority | Official repositories, maintainer design documents, issue trackers, security policies, and official community-maintained project specifications and standards | Project intent, implementation detail, known limitations, release status | Discussions may be informal, disputed, stale, or superseded |
| D — Empirical / research evidence | Peer-reviewed studies, reproducible experiments, benchmark reports, field research | UX, performance, reliability, and other empirical claims | Findings are bounded by method, sample, environment, date, and external validity |
| E — Expert secondary interpretation | Reputable technical books, specialist publications, recognized practitioner guidance | Explanation, synthesis, discovery, examples | Verify important claims against primary evidence; not normative authority |
| F — Community / anecdotal evidence | Forums, Q&A, issue comments, social posts, personal experience | Discover edge cases and questions worth investigating | Not sufficient alone for high-impact or mandatory claims |
| X — Unverified / generated material | AI-generated answers, unattributed excerpts, unsupported summaries | Search leads only | Not evidence until independently verified |

## 3. Claim-to-authority mapping

| Claim | Preferred authority |
|---|---|
| Web platform and accessibility requirements | Relevant W3C Recommendation or applicable standards body |
| HTTP, URI, and protocol behavior | Relevant IETF RFC and errata |
| ECMAScript semantics | ECMA-262; runtime documentation for host-specific behavior |
| Framework/library API | Official version-matched project documentation and release notes |
| Security controls | Applicable legal requirements, recognized security standards, official advisories |
| Software product quality model | Applicable ISO/IEC standard; do not reproduce paywalled normative text |
| UX and human behavior | Peer-reviewed research and scoped empirical studies |
| Performance | Reproducible measurements, field data, platform docs, disclosed methodology |
| License permissions | Exact license text and notices for the material |
| Tool/package status | Official repository, release metadata, registry, security advisories |

## 4. Precedence is scoped, not purely hierarchical

When sources disagree:

1. Confirm both address the same claim, product, jurisdiction, version, environment, and behavior.
2. Distinguish binding law, normative standards, recommendations, implementation notes, and examples.
3. Check version applicability; the newest source for another major version is not automatically controlling.
4. Prefer the responsible standards body, vendor, maintainer, or rights holder for claims within its remit.
5. Prefer specific evidence over a generic overview when authority and applicability are adequate.
6. Check publication status, supersession, errata, deprecation, and lifecycle.
7. Seek independent corroboration or reproducible evidence when consequences are material.

Legal requirements applicable to the project cannot be displaced by vendor recommendations. Framework guidance cannot redefine language semantics outside its scope. If disagreement remains, use the [conflict-resolution policy](./conflict-resolution-policy.md).

## 5. Source quality dimensions

Assess separately: authority, authenticity, applicability, status, traceability, method quality (for empirical work), independence of corroboration, and reuse permission. Do not collapse these into a numerical score unless a validated scoring model demonstrates value.

## 6. Prohibited shortcuts

- Popularity, search ranking, or AI confidence as authority.
- Marketing pages as normative standards.
- Drafts represented as final recommendations.
- Blogs used instead of available official docs for product behavior.
- Citations treated as proof of implementation compliance.
- Old sources treated as current because their URLs still resolve.

## 7. Related documents

- [Source verification](./source-verification-policy.md)
- [Conflict resolution](./conflict-resolution-policy.md)
- [Licensing and reuse](./licensing-policy.md)
- [Curated source registry](../sources/registry.md)
- [ADR 0003: Establish Source Governance and Provenance](../docs/decisions/0003-source-governance-and-provenance.md)
- [Knowledge Inheritance and Composition Model](../docs/architecture/knowledge-inheritance.md)
