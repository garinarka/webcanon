# Curated Source Registry

- Status: Proposed
- Maturity: `in-progress` (initial records checked; schema and automation pending)
- Scope: Initial manually curated source registry and maintenance rules
- Last reviewed: 2027-01-01

## 1. Purpose

This is an initial curated set, not an exhaustive bibliography or a claim that all WebCanon knowledge has been verified. A `verified` record means identity, status, version, and stated scope were checked on its access date. It does not mean every claim in the publication was independently validated or that the source applies to every project.

## 2. Initial records

### SRC-W3C-WCAG22

- **Title:** Web Content Accessibility Guidelines (WCAG) 2.2
- **Publisher:** World Wide Web Consortium (W3C)
- **URL:** https://www.w3.org/TR/WCAG22/
- **Class / type:** A — Normative authority; W3C Recommendation
- **Version / status:** WCAG 2.2; Recommendation dated 12 December 2024; status: current (latest published version at access)
- **Applicability:** Technology-neutral web content accessibility success criteria; consult supporting techniques for implementation.
- **Access date / state:** 2027-01-01 / `verified`
- **Reuse:** unknown (check W3C document license and exact notices before reproducing)
- **Limitations:** Does not address every accessibility need. Conformance requires evaluation against applicable criteria, not citation alone.

### SRC-ISO-IEC-25010-2023

- **Title:** ISO/IEC 25010:2023 — Product quality model
- **Publisher:** ISO / IEC
- **URL:** https://www.iso.org/standard/25010
- **Class / type:** A — Normative authority; International Standard
- **Version / status:** Edition 2; published November 2023; status: current
- **Applicability:** Product quality model for ICT and software products; publisher describes nine characteristics.
- **Access date / state:** 2027-01-01 / `verified`
- **Reuse:** Copyrighted standard (all rights reserved); use metadata and official abstract only, do not reproduce paid normative text
- **Limitations:** Reference model for specifying, measuring, and evaluating quality, not a universal checklist or certification.

### SRC-NIST-SP800-218-1.1

- **Title:** Secure Software Development Framework (SSDF) Version 1.1
- **Publisher:** National Institute of Standards and Technology (NIST)
- **URL:** https://csrc.nist.gov/pubs/sp/800/218/final
- **Class / type:** B — Primary issuing / implementation authority; NIST Special Publication
- **Version / status:** SP 800-218 v1.1; published February 2022; status: current (final)
- **Applicability:** High-level secure software development practices integrated into an SDLC.
- **Access date / state:** 2027-01-01 / `verified`
- **Reuse:** Generally US public domain (verify item-specific notices and third-party material before reuse)
- **Limitations:** Recommended practices, not automatically a legal mandate; apply proportionately.

### SRC-OWASP-ASVS-5.0.0

- **Title:** OWASP Application Security Verification Standard (ASVS)
- **Publisher:** OWASP Foundation / ASVS Project
- **URL:** https://asvs.owasp.org/
- **Release reference:** https://asvs.owasp.org/downloads/
- **Class / type:** C — Maintainer / project authority; security verification standard
- **Version / status:** 5.0.0; publication date: unknown; status: current (stable release at access)
- **Applicability:** Basis for testing web application technical security controls and secure-development requirements.
- **Access date / state:** 2027-01-01 / `verified`
- **Reuse:** CC BY-SA 4.0 per OWASP's [official project identity page](https://owasp.org/projects/asvs) (verify exact artifact and notices before reuse)
- **Limitations:** Select requirements appropriate to risk and scope; checklist completion alone does not prove security.

### SRC-ECMA-262-2025

- **Title:** ECMAScript 2025 Language Specification
- **Publisher:** Ecma International / TC39
- **URL:** https://tc39.es/ecma262/2025/
- **Class / type:** A — Normative authority; language specification
- **Version / status:** ECMAScript 2025 (16th edition); publication date: unknown; status: current
- **Applicability:** ECMAScript language semantics. Runtime and host APIs require separate platform/vendor documentation.
- **Access date / state:** 2027-01-01 / `verified`
- **Reuse:** unknown (check specification notices and repository license before reproducing text or assets)
- **Limitations:** Dated 2025 snapshot differs from the continuously updated current draft at https://tc39.es/ecma262/.

### SRC-CC-BY-4.0

- **Title:** Creative Commons Attribution 4.0 International — Legal Code
- **Publisher:** Creative Commons
- **URL:** https://creativecommons.org/licenses/by/4.0/legalcode
- **Class / type:** A — Normative authority; primary legal text for the CC BY 4.0 public license
- **Version / status:** 4.0; publication date: unknown; status: current (canonical legal code at access)
- **Applicability:** Material explicitly offered under CC BY 4.0 by a rights holder authorized to license it.
- **Access date / state:** 2027-01-01 / `verified`
- **Reuse:** unknown for reproducing the legal code text itself (check Creative Commons site terms); for works licensed under CC BY 4.0, follow the legal code's attribution, modification indication, and license-link requirements
- **Limitations:** Only grants rights the licensor can grant; other rights may still apply.

### SRC-SPDX-LICENSE-LIST

- **Title:** SPDX License List
- **Publisher:** SPDX Project / Linux Foundation
- **URL:** https://spdx.org/licenses/
- **Class / type:** B — Primary issuing / implementation authority; license identifier catalogue
- **Version / status:** SPDX License List 3.29.0 (2026-09-16); status: current at access (check current list and specification at use time)
- **Applicability:** Standardized identifiers and canonical URLs for common licenses and exceptions.
- **Access date / state:** 2027-01-01 / `verified`
- **Reuse:** unknown (follow SPDX site terms and preserve notices; verify exact artifact license before reproducing)
- **Limitations:** Identifier is not legal analysis; review actual license, exceptions, and compatibility.

### SRC-W3C-COPYRIGHT

- **Title:** Copyright and licensing framework
- **Publisher:** W3C
- **URL:** https://www.w3.org/copyright/
- **Class / type:** B — Primary issuing / implementation authority; primary rights-holder policy
- **Version / status:** living; status: current (living policy page)
- **Applicability:** Identifying W3C document, software, and test-suite license regimes.
- **Access date / state:** 2027-01-01 / `verified`
- **Reuse:** unknown (follow the notice on the specific W3C document or asset before reproducing)
- **Limitations:** Do not assume one license applies to every W3C artifact.

## 3. Maintenance rules

- Assign stable IDs; never reuse an ID for a different publication.
- Preserve superseded records and link successors.
- Update access dates only after actual rechecks.
- Keep source verification separate from knowledge-module maturity.
- Link knowledge claims to source IDs and exact sections where possible.
- Use `unknown` for unestablished version, license, or applicability.
- Do not mark a record verified from a search snippet alone.
- Apply review intervals and event-driven triggers from the [Source Verification Policy](../governance/source-verification-policy.md).

## 4. Current limitations

The registry is manually maintained. No crawler, freshness monitor, license detector, or schema validator exists yet.

## 5. Related documents

- [Source authority matrix](../governance/source-authority-matrix.md)
- [Source verification policy](../governance/source-verification-policy.md)
- [Conflict resolution policy](../governance/conflict-resolution-policy.md)
- [Licensing and reuse policy](../governance/licensing-policy.md)
- [ADR 0003: Establish Source Governance and Provenance](../docs/decisions/0003-source-governance-and-provenance.md)
