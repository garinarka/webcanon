# Curated Source Registry

- Status: Proposed
- Maturity: `in-progress` (initial records checked; schema and automation pending)
- Scope: Initial manually curated source registry and maintenance rules
- Last reviewed: 2027-01-02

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
- **URL:** https://www.iso.org/standard/78176.html
- **Class / type:** A — Normative authority; International Standard
- **Version / status:** Edition 2; published November 2023; status: current
- **Applicability:** Product quality model for ICT and software products; publisher describes nine characteristics.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted standard (all rights reserved); use metadata and official abstract only, do not reproduce paid normative text
- **Limitations:** Reference model for specifying, measuring, and evaluating quality, not a universal checklist or certification.

### SRC-NIST-SP800-218-1.1

- **Title:** Secure Software Development Framework (SSDF) Version 1.1
- **Publisher:** National Institute of Standards and Technology (NIST)
- **URL:** https://csrc.nist.gov/pubs/sp/800/218/final
- **Class / type:** B — Primary issuing / implementation authority; NIST Special Publication
- **Version / status:** SP 800-218 v1.1; published February 2022; status: current (final)
- **Applicability:** High-level secure software development practices integrated into an SDLC.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Generally US public domain (verify item-specific notices and third-party material before reuse)
- **Limitations:** Recommended practices, not automatically a legal mandate; apply proportionately. NIST SP 800-218 Rev. 1 (SSDF v1.2) Initial Public Draft is under development and is not yet a published replacement.

### SRC-OWASP-ASVS-5.0.0

- **Title:** OWASP Application Security Verification Standard (ASVS)
- **Publisher:** OWASP Foundation / ASVS Project
- **URL:** https://asvs.owasp.org/
- **Release reference:** https://asvs.owasp.org/downloads/
- **Class / type:** C — Maintainer / project authority; security verification standard
- **Version / status:** 5.0.0; published May 2025; status: current (stable release at access)
- **Applicability:** Basis for testing web application technical security controls and secure-development requirements.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** CC BY-SA 4.0 per OWASP's [official project identity page](https://owasp.org/projects/asvs) (verify exact artifact and notices before reuse)
- **Limitations:** Select requirements appropriate to risk and scope; checklist completion alone does not prove security.

### SRC-ECMA-262-2025

- **Title:** ECMAScript 2025 Language Specification
- **Publisher:** Ecma International / TC39
- **URL:** https://tc39.es/ecma262/2025/
- **Class / type:** A — Normative authority; language specification
- **Version / status:** ECMAScript 2025 (16th edition); published June 2025; status: superseded (superseded by `SRC-ECMA-262-2026`)
- **Applicability:** Historical ECMAScript 2025 language semantics only; use `SRC-ECMA-262-2026` for current baselines unless a target project explicitly pins ES2025.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** unknown (check specification notices and repository license before reproducing text or assets)
- **Limitations:** Superseded by `SRC-ECMA-262-2026`. Preserved for historical traceability per the [Source Verification Policy](../governance/source-verification-policy.md).

### SRC-ECMA-262-2026

- **Title:** ECMAScript 2026 Language Specification
- **Publisher:** Ecma International / TC39
- **URL:** https://262.ecma-international.org/17.0/
- **Class / type:** A — Normative authority; language specification
- **Version / status:** ECMA-262, 17th edition; approved 30 June 2026 and published June 2026; status: current (supersedes `SRC-ECMA-262-2025`)
- **Applicability:** ECMAScript language semantics. Runtime and host APIs require separate platform/vendor documentation.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** unknown (check the exact specification and repository notices before reproducing text or assets)
- **Limitations:** The living draft at https://tc39.es/ecma262/ may include finished proposals beyond the yearly snapshot; use the dated edition when a reproducible normative baseline is required.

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

### SRC-ISO-IEC-IEEE-29148-2018

- **Title:** ISO/IEC/IEEE 29148:2018 — Requirements engineering
- **Publisher:** ISO / IEC / IEEE
- **URL:** https://www.iso.org/standard/72089.html
- **Class / type:** A — Normative authority; International Standard
- **Version / status:** Edition 2; published November 2018; status: current (confirmed 2024; Edition 3 DIS is under development as of 2027-01-02 and is not yet a published replacement)
- **Applicability:** Requirements engineering processes and information items for systems and software products and services.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted standard (all rights reserved); cite metadata, official abstract, and link only; do not reproduce normative text
- **Limitations:** Recheck edition 3 project status before relying on edition 2 for new work.

### SRC-ISO-IEC-IEEE-42010-2022

- **Title:** ISO/IEC/IEEE 42010:2022 — Architecture description
- **Publisher:** ISO / IEC / IEEE
- **URL:** https://www.iso.org/standard/74393.html
- **Class / type:** A — Normative authority; International Standard
- **Version / status:** Edition 2; published November 2022; status: current
- **Applicability:** Requirements for the structure and expression of architecture descriptions, viewpoints, model kinds, and related frameworks.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted standard (all rights reserved); cite metadata, official abstract, and link only; do not reproduce normative text
- **Limitations:** Does not prescribe an architecture, architecture method, notation, or tool.

### SRC-ISO-IEC-IEEE-29119-1-2022

- **Title:** ISO/IEC/IEEE 29119-1:2022 — Software testing, Part 1: General concepts
- **Publisher:** ISO / IEC / IEEE
- **URL:** https://www.iso.org/standard/81291.html
- **Class / type:** A — Normative authority; International Standard
- **Version / status:** Edition 2; published January 2022; status: current
- **Applicability:** General concepts for the ISO/IEC/IEEE 29119 software testing series.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted standard (all rights reserved); cite metadata, official abstract, and link only; do not reproduce normative text
- **Limitations:** General concepts; consult relevant series parts for processes, documentation, or techniques.

### SRC-ISO-IEC-IEEE-29119-2-2021

- **Title:** ISO/IEC/IEEE 29119-2:2021 — Software testing, Part 2: Test processes
- **Publisher:** ISO / IEC / IEEE
- **URL:** https://www.iso.org/standard/79428.html
- **Class / type:** A — Normative authority; International Standard
- **Version / status:** Edition 2; published October 2021; status: current
- **Applicability:** Generic test processes to govern, manage, and implement software testing across lifecycle models.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted standard (all rights reserved); cite metadata, official abstract, and link only; do not reproduce normative text
- **Limitations:** Tailor processes to project context; it does not prescribe one mandatory test toolchain.

### SRC-ISO-IEC-IEEE-29119-3-2021

- **Title:** ISO/IEC/IEEE 29119-3:2021 — Software testing, Part 3: Test documentation
- **Publisher:** ISO / IEC / IEEE
- **URL:** https://www.iso.org/standard/79429.html
- **Class / type:** A — Normative authority; International Standard
- **Version / status:** Edition 2; published October 2021; status: current
- **Applicability:** Test documentation templates and work products associated with test processes.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted standard (all rights reserved); cite metadata, official abstract, and link only; do not reproduce normative text
- **Limitations:** Tailor documentation to risk; avoid unnecessary artefacts for low-risk work.

### SRC-ISO-IEC-IEEE-29119-4-2021

- **Title:** ISO/IEC/IEEE 29119-4:2021 — Software testing, Part 4: Test techniques
- **Publisher:** ISO / IEC / IEEE
- **URL:** https://www.iso.org/standard/79430.html
- **Class / type:** A — Normative authority; International Standard
- **Version / status:** Edition 2; published October 2021; status: current
- **Applicability:** Test design techniques used within test design and implementation.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted standard (all rights reserved); cite metadata, official abstract, and link only; do not reproduce normative text
- **Limitations:** Techniques should be selected according to requirement characteristics and risk.

### SRC-ISO-IEC-IEEE-29119-5-2024

- **Title:** ISO/IEC/IEEE 29119-5:2024 — Software testing, Part 5: Keyword-driven testing
- **Publisher:** ISO / IEC / IEEE
- **URL:** https://webstore.iec.ch/en/publication/104399
- **Class / type:** A — Normative authority; International Standard
- **Version / status:** Edition 2; published 19 December 2024; status: current
- **Applicability:** Keyword-driven test specifications, supporting frameworks, tooling, and data exchange.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted standard (all rights reserved); cite metadata, official abstract, and link only; do not reproduce normative text
- **Limitations:** Relevant only where a keyword-driven approach is selected.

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
