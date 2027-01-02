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

### SRC-W3C-WEB-STANDARDS

- **Title:** Web Standards
- **Publisher:** World Wide Web Consortium (W3C)
- **URL:** https://www.w3.org/standards/
- **Class / type:** B — Primary issuing / implementation authority; standards overview and catalogue
- **Version / status:** living; status: current (living overview page at access)
- **Applicability:** Identifies W3C standards and explains the role of Recommendations in the open web platform.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** W3C liability, trademark, and permissive license rules apply per page footer; check `SRC-W3C-COPYRIGHT` and exact page notices before reproducing.
- **Limitations:** An overview page is not a substitute for the specific normative specification.

### SRC-WHATWG-HTML

- **Title:** HTML Living Standard
- **Publisher:** WHATWG
- **URL:** https://html.spec.whatwg.org/multipage/
- **Class / type:** A — Normative authority; living web platform standard
- **Version / status:** living; last updated 1 January 2027; status: current (living standard at access)
- **Applicability:** HTML syntax, semantics, DOM integration, and browser processing behavior.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** CC BY 4.0 for specification text; BSD 3-Clause for portions incorporated into source code (verify section-specific notices in Acknowledgments before reproducing text or assets).
- **Limitations:** Dense normative specification; use explanatory material for learning, but resolve normative ambiguity against the standard.

### SRC-W3C-CSS-SNAPSHOT-2025

- **Title:** CSS Snapshot 2025
- **Publisher:** W3C CSS Working Group
- **URL:** https://www.w3.org/TR/css-2025/
- **Class / type:** B — Primary issuing / implementation authority; W3C Group Note (informative, non-normative)
- **Version / status:** Snapshot dated 18 September 2025; status: superseded (superseded by `SRC-W3C-CSS-SNAPSHOT-2026`)
- **Applicability:** Historical overview of CSS specification modules and their maturity as of 2025; use `SRC-W3C-CSS-SNAPSHOT-2026` for current CSS specification status.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** W3C Software and Document Notice and License ("permissive document license" linked on the specification page; verify exact notices before reproducing).
- **Limitations:** Superseded by `SRC-W3C-CSS-SNAPSHOT-2026` and preserved for historical traceability per the [Source Verification Policy](../governance/source-verification-policy.md). Informative Group Note whose primary audience is CSS implementers rather than authors; describes specification stability, not browser adoption.

### SRC-W3C-CSS-SNAPSHOT-2026

- **Title:** CSS Snapshot 2026
- **Publisher:** W3C CSS Working Group
- **URL:** https://www.w3.org/TR/css-2026/
- **Class / type:** B — Primary issuing / implementation authority; W3C Group Note (informative, non-normative)
- **Version / status:** Snapshot dated 22 June 2026; status: current (published Group Note; supersedes `SRC-W3C-CSS-SNAPSHOT-2025`)
- **Applicability:** Overview of CSS specification modules and their specification maturity as of 2026.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** W3C Software and Document Notice and License ("permissive document license" linked on the specification page; verify exact notices before reproducing).
- **Limitations:** Informative Group Note (not a W3C Recommendation) whose primary audience is CSS implementers, not authors; describes specification stability rather than browser adoption—check individual CSS module specifications and browser compatibility data.

### SRC-W3C-WAI-WCAG-OVERVIEW

- **Title:** WCAG 2 Overview
- **Publisher:** W3C Web Accessibility Initiative (WAI)
- **URL:** https://www.w3.org/WAI/standards-guidelines/wcag/
- **Class / type:** B — Primary issuing / implementation authority; explanatory overview and guidance
- **Version / status:** living; status: current (living overview page at access)
- **Applicability:** Explains WCAG versions, principles, supporting documents, and conformance model.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** W3C liability, trademark, and permissive license rules apply unless otherwise noted (see WAI "Permission to Use WAI Material" and exact page notices before reproducing).
- **Limitations:** Explanatory overview; use the dated WCAG Recommendation (`SRC-W3C-WCAG22`) for normative conformance criteria.

### SRC-MDN-HTML-SEMANTICS

- **Title:** Structuring content with HTML
- **Publisher:** MDN Web Docs (Mozilla Contributors)
- **URL:** https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content
- **Class / type:** E — Expert secondary interpretation; curated technical reference and educational documentation
- **Version / status:** living; status: current (living documentation at access)
- **Applicability:** Explanatory guidance for HTML structure, semantics, forms, links, images, and related authoring practices.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Text and documentation licensed under CC BY-SA 2.5 or later (attributed to Mozilla Contributors); code samples under CC0 1.0 (from 20 August 2010) or MIT (earlier); verify the specific page and embedded assets before reproducing.
- **Limitations:** Secondary explanatory resource, not a normative specification; resolve normative behavior against WHATWG HTML (`SRC-WHATWG-HTML`) and verify browser behavior where needed.

### SRC-W3C-DESIGN-PRINCIPLES

- **Title:** Web Platform Design Principles
- **Publisher:** W3C Technical Architecture Group (TAG)
- **URL:** https://www.w3.org/TR/design-principles/
- **Class / type:** B — Primary issuing / implementation authority; W3C Group Note (informative, non-normative)
- **Version / status:** W3C Group Note dated 21 December 2026 (with ongoing Editor's Draft); status: current (published Group Note at access)
- **Applicability:** Design principles for developing web platform technologies and specifications (primary audience: specification designers); high-level user-first principles inform web engineering ethos, not general product UX research or design systems.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** W3C Software and Document Notice and License ("permissive document license" linked on the document page; verify exact notices before reproducing).
- **Limitations:** Informative W3C TAG Group Note (not a W3C Recommendation or W3C-endorsed standard); intended for web platform specification design, not a substitute for normative specifications or empirical user research.

### SRC-WEBDEV-CORE-WEB-VITALS

- **Title:** Web Vitals
- **Publisher:** Google Chrome team / web.dev
- **URL:** https://web.dev/articles/vitals
- **Class / type:** B — Primary issuing / implementation authority; vendor performance guidance
- **Version / status:** living; published 4 May 2020, last updated 31 October 2024; status: current at access
- **Applicability:** Definitions, measurement methodology, and recommended thresholds for Google's Core Web Vitals.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Content licensed under CC BY 4.0 and code samples under Apache 2.0, except as otherwise noted, per Google for Developers Site Policies (verify specific page and asset exceptions before reproducing).
- **Limitations:** Metrics and thresholds can evolve; Core Web Vitals are Google-defined user-experience metrics, not a complete performance model or universal SLA.

### SRC-GOOGLE-SEO-STARTER

- **Title:** Search Engine Optimization (SEO) Starter Guide
- **Publisher:** Google Search Central
- **URL:** https://developers.google.com/search/docs/fundamentals/seo-starter-guide
- **Class / type:** B — Primary issuing / implementation authority; search-platform vendor guidance
- **Version / status:** living; last updated 2026-12-01; status: current at access
- **Applicability:** Guidance for making content understandable and discoverable by Google Search.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Content licensed under CC BY 4.0 and code samples under Apache 2.0, except as otherwise noted, per Google for Developers Site Policies (verify specific page and asset exceptions before reproducing).
- **Limitations:** Google-specific guidance; does not guarantee crawling, indexing, ranking, or outcomes on Google or other search engines.

### SRC-OWASP-TOP10-2025

- **Title:** OWASP Top 10:2025
- **Publisher:** OWASP Foundation / OWASP Top 10 Project
- **URL:** https://top10.owasp.org/2025/
- **Class / type:** C — Maintainer / project authority; security awareness document
- **Version / status:** 2025 release (8th installment); status: current (released version at access; canonical project reference https://owasp.org/Top10/2025/)
- **Applicability:** Awareness of prominent web application security risk categories.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Published 2025 release web page footer states Creative Commons Attribution 3.0 Unported (CC BY 3.0); verify exact repository and artifact license notices before reproducing (OWASP project policy may specify different terms for some artifacts).
- **Limitations:** Awareness document, not a complete security standard, risk assessment, or proof of application security.

### SRC-PHP-MANUAL

- **Title:** PHP Manual
- **Publisher:** The PHP Documentation Group / PHP Project
- **URL:** https://www.php.net/manual/en/
- **Class / type:** B — Primary issuing / implementation authority; official language and runtime documentation
- **Version / status:** Living manual; covers PHP 7.0.0 through PHP 8.x; status: current at access (manual front matter dated 2027-01-02)
- **Applicability:** PHP language reference, core runtime, built-in functions, extensions, configuration, security guidance, and migration documentation. Use the relevant section and changelog for the claim and target version.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Manual content (including user-contributed notes per About user notes) is licensed under Creative Commons Attribution 3.0 or later per the official manual copyright notice; verify individual notices and third-party material before reproducing.
- **Limitations:** Official project documentation, not a claim that PHP has a separately ratified formal language specification. Some pages describe extension or SAPI behavior rather than language semantics; identify the relevant layer.

### SRC-PHP-SUPPORTED-VERSIONS

- **Title:** PHP Supported Versions
- **Publisher:** The PHP Project
- **URL:** https://www.php.net/supported-versions.php
- **Class / type:** B — Primary issuing / implementation authority; official runtime lifecycle policy
- **Version / status:** Living support schedule; status: current at access
- **Applicability:** Active support, security-only support, and end-of-life dates for PHP release branches.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Metadata and factual lifecycle information; check site notices before reproducing substantial page content.
- **Limitations:** Lifecycle information changes over time. Recheck before making current support claims; a supported branch is not automatically the best target for a new project.

### SRC-PHP-RELEASES

- **Title:** PHP Releases
- **Publisher:** The PHP Project
- **URL:** https://www.php.net/releases/
- **Class / type:** B — Primary issuing / implementation authority; official release archive and announcements
- **Version / status:** Living release index; status: current at access
- **Applicability:** Official PHP release versions, dates, changelogs, release announcements, and supported-branch releases.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Metadata and factual release information; check exact notices before reproducing release assets or substantial text.
- **Limitations:** Historical release listings do not imply that a branch remains supported. Use `SRC-PHP-SUPPORTED-VERSIONS` for lifecycle status.

### SRC-PHP-86-RELEASE-ANNOUNCEMENT

- **Title:** PHP 8.6 Release Announcement
- **Publisher:** The PHP Project
- **URL:** https://www.php.net/releases/8.6/en.php
- **Class / type:** B — Primary issuing / implementation authority; official language release announcement
- **Version / status:** PHP 8.6.0; released 19 November 2026; status: current major/minor release line at access
- **Applicability:** High-level description of PHP 8.6 language and runtime additions, including partial function application, the `\Time\Duration` class, `Io\Poll` polling API, `clamp()`, `SortDirection` enum, and readonly property defaults.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Check the PHP website and manual notices before reproducing announcement text or assets.
- **Limitations:** Announcement is a release overview, not a complete specification or migration checklist. Consult the versioned manual and migration guide for detailed behavior and compatibility.

### SRC-PHP-83-MIGRATION

- **Title:** Migrating from PHP 8.2.x to PHP 8.3.x
- **Publisher:** The PHP Documentation Group / PHP Project
- **URL:** https://www.php.net/manual/en/migration83.php
- **Class / type:** B — Primary issuing / implementation authority; official version migration guide
- **Version / status:** PHP 8.3 migration guide; status: current for the 8.2-to-8.3 migration at access
- **Applicability:** New features (including typed class constants, dynamic class constant fetch, `#[\Override]`, `json_validate()`), backward-incompatible changes, and deprecations when upgrading from PHP 8.2 to PHP 8.3.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PHP Manual content is covered by the manual's Creative Commons Attribution 3.0 or later notice; verify individual notices and third-party material before reproducing.
- **Limitations:** Covers the 8.2-to-8.3 transition only; review each intervening migration guide when upgrading across multiple branches.

### SRC-PHP-84-MIGRATION

- **Title:** Migrating from PHP 8.3.x to PHP 8.4.x
- **Publisher:** The PHP Documentation Group / PHP Project
- **URL:** https://www.php.net/manual/en/migration84.php
- **Class / type:** B — Primary issuing / implementation authority; official version migration guide
- **Version / status:** PHP 8.4 migration guide; status: current for the 8.3-to-8.4 migration at access
- **Applicability:** New features (including property hooks, asymmetric property visibility, lazy objects, `#[\Deprecated]`), backward-incompatible changes, and deprecations when upgrading from PHP 8.3 to PHP 8.4.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PHP Manual content is covered by the manual's Creative Commons Attribution 3.0 or later notice; verify individual notices and third-party material before reproducing.
- **Limitations:** Covers the 8.3-to-8.4 transition only; review each intervening migration guide when upgrading across multiple branches.

### SRC-PHP-85-MIGRATION

- **Title:** Migrating from PHP 8.4.x to PHP 8.5.x
- **Publisher:** The PHP Documentation Group / PHP Project
- **URL:** https://www.php.net/manual/en/migration85.php
- **Class / type:** B — Primary issuing / implementation authority; official version migration guide
- **Version / status:** PHP 8.5 migration guide; status: current for the 8.4-to-8.5 migration at access
- **Applicability:** New features (including the always-enabled URI extension, pipe operator, `clone()` with `$withProperties`, `#[\NoDiscard]`, closures and first-class callables in constant expressions), backward-incompatible changes, and deprecations when upgrading from PHP 8.4 to PHP 8.5.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PHP Manual content is covered by the manual's Creative Commons Attribution 3.0 or later notice; verify individual notices and third-party material before reproducing.
- **Limitations:** Covers the 8.4-to-8.5 transition only; review each intervening migration guide when upgrading across multiple branches.

### SRC-PHP-86-MIGRATION

- **Title:** Migrating from PHP 8.5.x to PHP 8.6.x
- **Publisher:** The PHP Documentation Group / PHP Project
- **URL:** https://www.php.net/manual/en/migration86.php
- **Class / type:** B — Primary issuing / implementation authority; official version migration guide
- **Version / status:** PHP 8.6 migration guide; status: current for the 8.5-to-8.6 migration at access
- **Applicability:** New features, backward-incompatible changes, deprecated features, and other migration considerations when upgrading from PHP 8.5 to PHP 8.6.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PHP Manual content is covered by the manual's Creative Commons Attribution 3.0 or later notice; verify individual notices and third-party material before reproducing.
- **Limitations:** Covers the 8.5-to-8.6 transition only. Projects upgrading across multiple minor branches must also review each intervening migration guide and relevant release notes.

### SRC-LARAVEL-13X-DOCS

- **Title:** Laravel 13.x Documentation
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x
- **Class / type:** B — Primary issuing / implementation authority; official framework documentation
- **Version / status:** Laravel 13.x documentation track; living documentation; status: current at access
- **Applicability:** Framework APIs, architecture, HTTP, validation, authentication, authorization, Eloquent, testing, and deployment. Use the versioned page relevant to the claim.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** The 13.x documentation branch is a moving track, not an immutable patch-level snapshot. Confirm the installed framework version and changelog before applying guidance.

### SRC-LARAVEL-13X-RELEASES

- **Title:** Laravel Release Notes and Support Policy
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/releases
- **Class / type:** B — Primary issuing / implementation authority; official framework release and support policy
- **Version / status:** Laravel 13.x release notes; living page; status: current at access
- **Applicability:** Semantic versioning, supported PHP versions, release dates, bug-fix and security-fix support windows, and major-version changes.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Support dates and supported runtime versions can change. Recheck before making current support claims; framework support does not guarantee compatibility of every third-party dependency.

### SRC-LARAVEL-13X-UPGRADE

- **Title:** Laravel Upgrade Guide (12.x to 13.0)
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/upgrade
- **Class / type:** B — Primary issuing / implementation authority; official framework upgrade guide
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** High-, medium-, and low-impact breaking changes, dependency floor updates (e.g., `laravel/framework` `^13.0`, `phpunit/phpunit` `^12.0`, `pestphp/pest` `^4.0`), and migration steps from Laravel 12.x to 13.0.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Covers upgrading from Laravel 12.x to 13.0 only; projects upgrading across multiple major versions must review each intervening upgrade guide.

### SRC-LARAVEL-13X-LIFECYCLE

- **Title:** Laravel Request Lifecycle
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/lifecycle
- **Class / type:** B — Primary issuing / implementation authority; official framework architecture documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Application entry, bootstrap, service providers, HTTP kernel/application handling, routing, middleware, and response lifecycle.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** High-level lifecycle description; inspect the installed framework source and application skeleton for version- and project-specific details.

### SRC-LARAVEL-13X-CONTAINER

- **Title:** Laravel Service Container
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/container
- **Class / type:** B — Primary issuing / implementation authority; official framework component documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Dependency injection, automatic resolution, bindings, contextual bindings, and container resolution behavior.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Binding lifecycle and resolution behavior must be evaluated against long-running workers and the actual application runtime.

### SRC-LARAVEL-13X-PROVIDERS

- **Title:** Laravel Service Providers
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/providers
- **Class / type:** B — Primary issuing / implementation authority; official framework component documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Application bootstrapping, provider registration, register/boot phases, and deferred providers.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Application skeleton and provider registration conventions can differ between major versions; verify the installed project structure.

### SRC-LARAVEL-13X-ROUTING

- **Title:** Laravel Routing
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/routing
- **Class / type:** B — Primary issuing / implementation authority; official framework HTTP documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Route declaration, route groups, named routes, route model binding, and routing behavior.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Route registration and middleware configuration must be checked against the installed major version and application's bootstrap configuration.

### SRC-LARAVEL-13X-MIDDLEWARE

- **Title:** Laravel Middleware
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/middleware
- **Class / type:** B — Primary issuing / implementation authority; official framework HTTP documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** HTTP request filtering, middleware registration, aliases, groups, and pipeline behavior.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Middleware order and defaults depend on the effective application configuration; inspect the actual stack.

### SRC-LARAVEL-13X-CSRF

- **Title:** Laravel CSRF Protection
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/csrf
- **Class / type:** B — Primary issuing / implementation authority; official framework HTTP security documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Request forgery protection via `PreventRequestForgery` middleware, `Sec-Fetch-Site` origin verification, token fallback, and exclusion configuration.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Applies to browser-based stateful request models; does not replace server-side authorization or API token security controls.

### SRC-LARAVEL-13X-REQUESTS

- **Title:** Laravel HTTP Requests
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/requests
- **Class / type:** B — Primary issuing / implementation authority; official framework HTTP documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Request object, input, cookies, files, headers, and request access patterns.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Request access is not equivalent to validation, authorization, or safe interpretation of untrusted data.

### SRC-LARAVEL-13X-VALIDATION

- **Title:** Laravel Validation
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/validation
- **Class / type:** B — Primary issuing / implementation authority; official framework validation documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Validator rules, validated input, Form Requests, and validation error behavior.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Validation does not establish authorization or replace database constraints and domain invariants.

### SRC-LARAVEL-13X-AUTHENTICATION

- **Title:** Laravel Authentication
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/authentication
- **Class / type:** B — Primary issuing / implementation authority; official framework authentication documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Guards, user providers, authentication configuration, and framework authentication behavior.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** First-party packages such as Sanctum and Passport have independent versioning and security considerations; do not infer their behavior from framework-core documentation.

### SRC-LARAVEL-13X-AUTHORIZATION

- **Title:** Laravel Authorization
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/authorization
- **Class / type:** B — Primary issuing / implementation authority; official framework authorization documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Gates, policies, and authorization of user actions against application resources.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Framework mechanisms do not automatically guarantee object-, tenant-, or function-level authorization; application policy and tests remain necessary.

### SRC-LARAVEL-13X-ELOQUENT

- **Title:** Laravel Eloquent ORM
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/eloquent
- **Class / type:** B — Primary issuing / implementation authority; official framework ORM documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Models, relationships, query behavior, mass assignment, persistence, and ORM lifecycle.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Eloquent does not replace database-engine knowledge, schema constraints, transaction reasoning, or query review.

### SRC-LARAVEL-13X-DEPLOYMENT

- **Title:** Laravel Deployment
- **Publisher:** Laravel / The Laravel Team
- **URL:** https://laravel.com/docs/13.x/deployment
- **Class / type:** B — Primary issuing / implementation authority; official framework deployment documentation
- **Version / status:** Laravel 13.x documentation track; living page; status: current at access
- **Applicability:** Minimum PHP version and extensions, web-server document root, writable directories, and production deployment considerations.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/laravel/docs, 13.x branch) is licensed under the MIT License (Copyright (c) Taylor Otwell); website design, branding, and trademarks are separate—prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Deployment guidance is a starting point, not a substitute for infrastructure-specific hardening and operational verification.

### SRC-POSTGRESQL-VERSIONING

- **Title:** PostgreSQL Versioning Policy
- **Publisher:** PostgreSQL Global Development Group
- **URL:** https://www.postgresql.org/support/versioning/
- **Class / type:** B — Primary issuing / implementation authority; official release and support policy
- **Version / status:** Living policy; status: current at access
- **Applicability:** Major releases, supported branches, patch releases, end-of-life dates.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PostgreSQL License (permissive notice at postgresql.org/docs/19/legalnotice.html); prefer linking and original summaries, and preserve required copyright/license notices if reproducing.
- **Limitations:** Recheck before selecting or claiming production support.

### SRC-POSTGRESQL-19-DOCS

- **Title:** PostgreSQL 19 Documentation
- **Publisher:** PostgreSQL Global Development Group
- **URL:** https://www.postgresql.org/docs/19/
- **Class / type:** B — Primary issuing / implementation authority; official versioned database documentation
- **Version / status:** PostgreSQL 19.0; released 2026-11-19; status: current
- **Applicability:** PostgreSQL 19 SQL, schema, queries, administration, security, performance, operations.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PostgreSQL License (permissive notice at postgresql.org/docs/19/legalnotice.html); prefer linking and original summaries, and preserve required copyright/license notices if reproducing.
- **Limitations:** Verify patch version, extensions, and configuration.

### SRC-POSTGRESQL-19-TRANSACTIONS

- **Title:** PostgreSQL 19 Transactions Tutorial
- **Publisher:** PostgreSQL Global Development Group
- **URL:** https://www.postgresql.org/docs/19/tutorial-transactions.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned database documentation
- **Version / status:** PostgreSQL 19; status: current
- **Applicability:** Transaction blocks, commit, rollback, atomic multi-statement operations.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PostgreSQL License (permissive notice at postgresql.org/docs/19/legalnotice.html); prefer linking and original summaries, and preserve required copyright/license notices if reproducing.
- **Limitations:** Introductory model; consult command-specific documentation for exceptions.

### SRC-POSTGRESQL-19-ISOLATION

- **Title:** PostgreSQL 19 Transaction Isolation
- **Publisher:** PostgreSQL Global Development Group
- **URL:** https://www.postgresql.org/docs/19/transaction-iso.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned concurrency documentation
- **Version / status:** PostgreSQL 19; status: current
- **Applicability:** Isolation levels, MVCC snapshots, anomalies, serialization failures.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PostgreSQL License (permissive notice at postgresql.org/docs/19/legalnotice.html); prefer linking and original summaries, and preserve required copyright/license notices if reproducing.
- **Limitations:** PostgreSQL-specific; do not generalize to other engines.

### SRC-POSTGRESQL-19-CONSTRAINTS

- **Title:** PostgreSQL 19 Constraints
- **Publisher:** PostgreSQL Global Development Group
- **URL:** https://www.postgresql.org/docs/19/ddl-constraints.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned SQL documentation
- **Version / status:** PostgreSQL 19; status: current
- **Applicability:** CHECK, NOT NULL, UNIQUE, primary-key, foreign-key, exclusion constraints.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PostgreSQL License (permissive notice at postgresql.org/docs/19/legalnotice.html); prefer linking and original summaries, and preserve required copyright/license notices if reproducing.
- **Limitations:** Constraint semantics differ across engines.

### SRC-POSTGRESQL-19-INDEXES

- **Title:** PostgreSQL 19 Indexes
- **Publisher:** PostgreSQL Global Development Group
- **URL:** https://www.postgresql.org/docs/19/indexes.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned performance documentation
- **Version / status:** PostgreSQL 19; status: current
- **Applicability:** Index types, multicolumn, expression and partial indexes, index usage.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PostgreSQL License (permissive notice at postgresql.org/docs/19/legalnotice.html); prefer linking and original summaries, and preserve required copyright/license notices if reproducing.
- **Limitations:** Index utility depends on workload, statistics, data distribution, and plans.

### SRC-POSTGRESQL-19-BACKUP

- **Title:** PostgreSQL 19 Backup and Restore
- **Publisher:** PostgreSQL Global Development Group
- **URL:** https://www.postgresql.org/docs/19/backup.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned operations documentation
- **Version / status:** PostgreSQL 19; status: current
- **Applicability:** SQL dumps, filesystem backups, continuous archiving, WAL, PITR.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PostgreSQL License (permissive notice at postgresql.org/docs/19/legalnotice.html); prefer linking and original summaries, and preserve required copyright/license notices if reproducing.
- **Limitations:** Validate against topology, RPO/RTO, storage, and restore procedure.

### SRC-POSTGRESQL-19-AUTH

- **Title:** PostgreSQL 19 Client Authentication
- **Publisher:** PostgreSQL Global Development Group
- **URL:** https://www.postgresql.org/docs/19/client-authentication.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned security documentation
- **Version / status:** PostgreSQL 19; status: current
- **Applicability:** Client authentication, `pg_hba.conf`, methods, trust boundaries.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PostgreSQL License (permissive notice at postgresql.org/docs/19/legalnotice.html); prefer linking and original summaries, and preserve required copyright/license notices if reproducing.
- **Limitations:** Review against network topology, TLS, roles, and operations.

### SRC-MYSQL-84-DOCS

- **Title:** MySQL 8.4 Reference Manual
- **Publisher:** Oracle Corporation / MySQL
- **URL:** https://dev.mysql.com/doc/refman/8.4/en/
- **Class / type:** B — Primary issuing / implementation authority; official versioned database documentation
- **Version / status:** MySQL 8.4 LTS track; status: current
- **Applicability:** MySQL 8.4 server, SQL, storage engines, security, performance, operations.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted Oracle documentation (explicitly NOT distributed under a GPL license per the MySQL 8.4 Reference Manual legal notice; restricted redistribution); link and summarize in original language rather than reproducing substantial text.
- **Limitations:** Edition, configuration, engine, and patch level can affect behavior.

### SRC-MYSQL-84-INNODB

- **Title:** MySQL 8.4 InnoDB Storage Engine
- **Publisher:** Oracle Corporation / MySQL
- **URL:** https://dev.mysql.com/doc/refman/8.4/en/innodb-introduction.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned storage-engine documentation
- **Version / status:** MySQL 8.4; status: current
- **Applicability:** InnoDB transactions, crash recovery, row locks, clustered indexes, MVCC.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted Oracle documentation (explicitly NOT distributed under a GPL license per the MySQL 8.4 Reference Manual legal notice; restricted redistribution); link and summarize in original language rather than reproducing substantial text.
- **Limitations:** InnoDB-specific; other storage engines may differ.

### SRC-MYSQL-84-ISOLATION

- **Title:** MySQL 8.4 InnoDB Transaction Isolation
- **Publisher:** Oracle Corporation / MySQL
- **URL:** https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned concurrency documentation
- **Version / status:** MySQL 8.4; status: current
- **Applicability:** InnoDB isolation levels and concurrency behavior.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted Oracle documentation (explicitly NOT distributed under a GPL license per the MySQL 8.4 Reference Manual legal notice; restricted redistribution); link and summarize in original language rather than reproducing substantial text.
- **Limitations:** Isolation names do not imply identical semantics across engines.

### SRC-MYSQL-84-PRIVILEGES

- **Title:** MySQL 8.4 Privileges
- **Publisher:** Oracle Corporation / MySQL
- **URL:** https://dev.mysql.com/doc/refman/8.4/en/privileges-provided.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned security documentation
- **Version / status:** MySQL 8.4; status: current
- **Applicability:** Global, database, table, column, routine privileges; static and dynamic privileges.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted Oracle documentation (explicitly NOT distributed under a GPL license per the MySQL 8.4 Reference Manual legal notice; restricted redistribution); link and summarize in original language rather than reproducing substantial text.
- **Limitations:** Inspect effective grants, roles, authentication, and server configuration.

### SRC-MYSQL-84-MYSQLDUMP

- **Title:** MySQL 8.4 mysqldump
- **Publisher:** Oracle Corporation / MySQL
- **URL:** https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html
- **Class / type:** B — Primary issuing / implementation authority; official versioned backup-tool documentation
- **Version / status:** MySQL 8.4; status: current
- **Applicability:** Logical backups, consistency options, required privileges, restore caveats.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted Oracle documentation (explicitly NOT distributed under a GPL license per the MySQL 8.4 Reference Manual legal notice; restricted redistribution); link and summarize in original language rather than reproducing substantial text.
- **Limitations:** `--single-transaction` consistency applies to transactional tables; concurrent DDL can invalidate dump.

### SRC-PHP-FPM-MANUAL

- **Title:** PHP FastCGI Process Manager
- **Publisher:** The PHP Documentation Group / PHP Project
- **URL:** https://www.php.net/manual/en/install.fpm.php
- **Class / type:** B — Primary issuing / implementation authority; official PHP SAPI documentation
- **Version / status:** PHP Manual; living; status: current at access
- **Applicability:** FPM architecture, installation, process management, pools, FastCGI deployment.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PHP Manual content (including user-contributed notes per About user notes) is licensed under Creative Commons Attribution 3.0 or later per the official manual copyright notice; verify individual notices and third-party material before reproducing.
- **Limitations:** Build/platform/configuration dependent; never expose FPM to untrusted networks.

### SRC-PHP-FPM-CONFIGURATION

- **Title:** PHP-FPM Configuration
- **Publisher:** The PHP Documentation Group / PHP Project
- **URL:** https://www.php.net/manual/en/install.fpm.configuration.php
- **Class / type:** B — Primary issuing / implementation authority; official PHP configuration reference
- **Version / status:** PHP Manual; living; status: current at access
- **Applicability:** FPM global and pool directives, listeners, process manager, status and slow logs.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** PHP Manual content (including user-contributed notes per About user notes) is licensed under Creative Commons Attribution 3.0 or later per the official manual copyright notice; verify individual notices and third-party material before reproducing.
- **Limitations:** Defaults and directives vary by PHP version and platform.

### SRC-NGINX-PROXY

- **Title:** Nginx ngx_http_proxy_module
- **Publisher:** F5, Inc. / Nginx
- **URL:** https://nginx.org/en/docs/http/ngx_http_proxy_module.html
- **Class / type:** B — Primary issuing / implementation authority; official server module reference
- **Version / status:** Living Nginx documentation; status: current at access
- **Applicability:** Reverse proxying, upstream request/response, forwarded headers, timeouts, `proxy_pass`.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Nginx software is licensed under a 2-clause BSD license (nginx.org/LICENSE); nginx.org documentation pages do not state a separate page license—follow site notices and prefer linking and original summaries.
- **Limitations:** Defaults and directive availability depend on Nginx version and build.

### SRC-NGINX-HTTPS

- **Title:** Nginx Configuring HTTPS Servers
- **Publisher:** F5, Inc. / Nginx
- **URL:** https://nginx.org/en/docs/http/configuring_https_servers.html
- **Class / type:** B — Primary issuing / implementation authority; official TLS server configuration guidance
- **Version / status:** Living Nginx documentation; status: current at access
- **Applicability:** HTTPS listeners, certificates, private keys, protocol configuration, SNI.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Nginx software is licensed under a 2-clause BSD license (nginx.org/LICENSE); nginx.org documentation pages do not state a separate page license—follow site notices and prefer linking and original summaries.
- **Limitations:** Review TLS policy against current cryptographic guidance and deployed OpenSSL.

### SRC-DOCKER-BUILD-BEST-PRACTICES

- **Title:** Docker Build Best Practices
- **Publisher:** Docker, Inc.
- **URL:** https://docs.docker.com/build/building/best-practices/
- **Class / type:** B — Primary issuing / implementation authority; official container build documentation
- **Version / status:** Living Docker documentation; status: current at access
- **Applicability:** Multi-stage builds, image layers, cache, image size, Dockerfile maintenance.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Docker documentation source repository (github.com/docker/docs) is licensed under Apache License 2.0 (trademarks and brand assets separate); prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Not a complete supply-chain or runtime security assessment.

### SRC-DOCKER-VOLUMES

- **Title:** Docker Volumes
- **Publisher:** Docker, Inc.
- **URL:** https://docs.docker.com/engine/storage/volumes/
- **Class / type:** B — Primary issuing / implementation authority; official storage documentation
- **Version / status:** Living Docker documentation; status: current at access
- **Applicability:** Persistent container data, volume lifecycle, bind mounts, storage management.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Docker documentation source repository (github.com/docker/docs) is licensed under Apache License 2.0 (trademarks and brand assets separate); prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Volumes are not backups; retention and restore are separate.

### SRC-DOCKER-NETWORKING

- **Title:** Docker Networking Overview
- **Publisher:** Docker, Inc.
- **URL:** https://docs.docker.com/engine/network/
- **Class / type:** B — Primary issuing / implementation authority; official networking documentation
- **Version / status:** Living Docker documentation; status: current at access
- **Applicability:** Container interfaces, bridges, routing, DNS, service connectivity.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Docker documentation source repository (github.com/docker/docs) is licensed under Apache License 2.0 (trademarks and brand assets separate); prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Network reachability is not application authorization.

### SRC-DOCKER-SECURITY

- **Title:** Docker Engine Security
- **Publisher:** Docker, Inc.
- **URL:** https://docs.docker.com/engine/security/
- **Class / type:** B — Primary issuing / implementation authority; official container security documentation
- **Version / status:** Living Docker documentation; status: current at access
- **Applicability:** Daemon attack surface, namespaces, cgroups, container configuration, kernel security.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Docker documentation source repository (github.com/docker/docs) is licensed under Apache License 2.0 (trademarks and brand assets separate); prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Not a complete threat model; containers share the host kernel.

### SRC-DOCKER-ROOTLESS

- **Title:** Docker Rootless Mode
- **Publisher:** Docker, Inc.
- **URL:** https://docs.docker.com/engine/security/rootless/
- **Class / type:** B — Primary issuing / implementation authority; official Docker security documentation
- **Version / status:** Living Docker documentation; status: current at access
- **Applicability:** Unprivileged daemon and containers, prerequisites, UID/GID mapping.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Docker documentation source repository (github.com/docker/docs) is licensed under Apache License 2.0 (trademarks and brand assets separate); prefer linking and original summaries and verify exact notices before reproducing.
- **Limitations:** Mitigates some risks but does not eliminate kernel, daemon, image, or app vulnerabilities.

### SRC-MYSQL-RELEASES

- **Title:** MySQL Releases: Innovation and LTS
- **Publisher:** Oracle Corporation / MySQL
- **URL:** https://dev.mysql.com/doc/refman/8.4/en/mysql-releases.html
- **Class / type:** B — Primary issuing / implementation authority; official release and lifecycle policy
- **Version / status:** MySQL 8.4 Reference Manual; living release policy; status: current at access
- **Applicability:** Distinction between LTS and Innovation release tracks, support expectations, version numbering, and upgrade paths.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Copyrighted Oracle documentation (explicitly NOT distributed under a GPL license per the MySQL 8.4 Reference Manual legal notice; restricted redistribution); link and summarize in original language rather than reproducing substantial text.
- **Limitations:** Release numbering and currently preferred LTS tracks can evolve. MySQL 8.4 is an LTS series but is not necessarily the newest LTS series; verify current product lifecycle before deployment decisions.

### SRC-MICROSOFT-ARCH-STYLES

- **Title:** Architecture Styles
- **Publisher:** Microsoft
- **URL:** https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/
- **Class / type:** E — Expert secondary interpretation; vendor architecture guidance
- **Version / status:** Living Microsoft Learn documentation; status: current at access
- **Applicability:** Architecture style constraints, trade-offs, selection from workload requirements and quality attributes.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Microsoft Learn documentation repositories generally license documentation text under CC BY 4.0 and code samples separately under MIT (verified directly on github.com/dotnet/docs); verify page-specific notices, embedded assets, and trademarks before reproducing, preserve attribution, and indicate modifications.
- **Limitations:** Cloud architecture guidance includes Azure context and is Class E (not normative authority) for general vendor-neutral architecture decisions; adapt concepts to the target platform and workload.

### SRC-MICROSOFT-WEB-ARCH

- **Title:** Common Web Application Architectures
- **Publisher:** Microsoft
- **URL:** https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures
- **Class / type:** E — Expert secondary interpretation; vendor application architecture guidance
- **Version / status:** Living Microsoft Learn documentation; status: current at access
- **Applicability:** Layered web application structures, separation of concerns, dependency and maintainability trade-offs.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Microsoft Learn documentation repositories generally license documentation text under CC BY 4.0 and code samples separately under MIT (verified directly on github.com/dotnet/docs); verify page-specific notices, embedded assets, and trademarks before reproducing, preserve attribution, and indicate modifications.
- **Limitations:** Examples use .NET and guidance is Class E (not normative authority) for general vendor-neutral architecture decisions; architectural concepts must not be mistaken for PHP/Laravel-specific implementation instructions.

### SRC-MICROSOFT-DOMAIN-ANALYSIS

- **Title:** Use Domain Analysis to Model Microservices
- **Publisher:** Microsoft
- **URL:** https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis
- **Class / type:** E — Expert secondary interpretation; vendor domain-driven design guidance
- **Version / status:** Living Microsoft Learn documentation; status: current at access
- **Applicability:** Domain analysis, bounded contexts, ubiquitous language, entities, aggregates, and domain boundaries.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Microsoft Learn documentation repositories generally license documentation text under CC BY 4.0 and code samples separately under MIT (verified directly on github.com/dotnet/docs); verify page-specific notices, embedded assets, and trademarks before reproducing, preserve attribution, and indicate modifications.
- **Limitations:** Presented in a microservices context and Class E (not normative authority) for general domain modeling decisions; DDD concepts do not require a microservices deployment.

### SRC-AWS-HEXAGONAL

- **Title:** Hexagonal Architecture Pattern
- **Publisher:** Amazon Web Services
- **URL:** https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/hexagonal-architecture.html
- **Class / type:** E — Expert secondary interpretation; vendor architecture pattern guidance
- **Version / status:** Living AWS Prescriptive Guidance; status: current at access
- **Applicability:** Ports and adapters, dependency inversion, application/domain isolation, and adapter boundaries.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** AWS documentation prose is licensed under CC BY-SA 4.0 and code samples separately under MIT-0; trademarks and third-party assets remain separate. Adapting or redistributing prose triggers CC BY-SA 4.0 ShareAlike obligations—prefer linking and original summaries and verify exact page notices before reproducing.
- **Limitations:** AWS examples use AWS services and guidance is Class E (not normative authority) for general vendor-neutral architecture decisions; apply the pattern independently of the vendor-specific implementation.

### SRC-AWS-HEXAGONAL-BEST-PRACTICES

- **Title:** Best Practices for Hexagonal Architecture
- **Publisher:** Amazon Web Services
- **URL:** https://docs.aws.amazon.com/prescriptive-guidance/latest/hexagonal-architectures/best-practices.html
- **Class / type:** E — Expert secondary interpretation; vendor architecture implementation guidance
- **Version / status:** Living AWS Prescriptive Guidance; status: current at access
- **Applicability:** Practical boundaries between entry points, domain logic, ports, and secondary adapters.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** AWS documentation prose is licensed under CC BY-SA 4.0 and code samples separately under MIT-0; trademarks and third-party assets remain separate. Adapting or redistributing prose triggers CC BY-SA 4.0 ShareAlike obligations—prefer linking and original summaries and verify exact page notices before reproducing.
- **Limitations:** Example folder structures are illustrative and Class E (not normative authority) for general vendor-neutral architecture decisions; validate abstraction cost and framework conventions.

### SRC-OPENAI-CODEX-AGENTS

- **Title:** Custom instructions with AGENTS.md
- **Publisher:** OpenAI
- **URL:** https://learn.chatgpt.com/docs/agent-configuration/agents-md
- **Class / type:** B — Primary issuing / implementation authority; official Codex product documentation
- **Version / status:** Living product documentation; status: current at access
- **Applicability:** Codex global and repository instruction discovery, nested instruction composition, override files, configurable fallback names, and context limits.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** No open documentation license is stated on the page (reuse permission unknown; subject to OpenAI terms); link and summarize in original language rather than reproducing substantial documentation text or product assets.
- **Limitations:** Codex-specific behavior. Discovery and precedence must not be generalized to other agent products or API integrations.

### SRC-GOOGLE-GEMINI-CLI-CONTEXT

- **Title:** Provide context with GEMINI.md files
- **Publisher:** Google / Gemini CLI maintainers
- **URL:** https://geminicli.com/docs/cli/gemini-md/
- **Class / type:** B — Primary issuing / implementation authority; official Gemini CLI product documentation
- **Version / status:** Living Gemini CLI documentation (rendered from github.com/google-gemini/gemini-cli default branch); status: current at access
- **Applicability:** Gemini CLI global, workspace, ancestor, and just-in-time context discovery; `/memory` commands; `@file` imports; configurable context filenames.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/google-gemini/gemini-cli) is licensed under Apache License 2.0 (trademarks and brand assets separate); prefer linking and original summaries and verify file-specific notices before reproducing.
- **Limitations:** Gemini CLI-specific behavior; exact discovery may depend on configured workspace roots, trusted roots, and settings.

### SRC-GOOGLE-GEMINI-CLI-MEMPORT

- **Title:** Memory Import Processor
- **Publisher:** Google / Gemini CLI maintainers
- **URL:** https://geminicli.com/docs/reference/memport/
- **Class / type:** B — Primary issuing / implementation authority; official Gemini CLI reference documentation
- **Version / status:** Living Gemini CLI documentation (rendered from github.com/google-gemini/gemini-cli default branch); status: current at access
- **Applicability:** Gemini CLI `@file` import syntax (relative and absolute paths), nested import depth limit (default 5), circular import detection, `validateImportPath` allowed-directory check, and code-block exclusion.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Official documentation source repository (github.com/google-gemini/gemini-cli) is licensed under Apache License 2.0 (trademarks and brand assets separate); prefer linking and original summaries and verify file-specific notices before reproducing.
- **Limitations:** Gemini CLI-specific import processor behavior; other agents must not be assumed to expand `@file` directives.

### SRC-GITHUB-COPILOT-INSTRUCTIONS

- **Title:** Adding repository custom instructions for GitHub Copilot
- **Publisher:** GitHub
- **URL:** https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions
- **Class / type:** B — Primary issuing / implementation authority; official GitHub Copilot product documentation
- **Version / status:** Living GitHub Docs; status: current at access
- **Applicability:** Repository-wide `.github/copilot-instructions.md`, recursive `.github/instructions/**/*.instructions.md` (`applyTo`, optional `excludeAgent`), agent instruction files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`), repository-level Copilot code review toggle, and PR head-branch loading.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** GitHub Docs source repository (github.com/github/docs) licenses documentation content under CC BY 4.0 and code separately under the MIT License (trademarks, logos, and third-party assets separate); prefer linking and original summaries, preserve attribution, and indicate modifications if reproducing.
- **Limitations:** Support varies by Copilot feature and client. GitHub.com, IDEs, code review, and cloud agent surfaces must not be assumed to behave identically.

### SRC-GITHUB-COPILOT-CUSTOM-INSTRUCTIONS

- **Title:** Custom instructions for GitHub Copilot
- **Publisher:** GitHub
- **URL:** https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions
- **Class / type:** B — Primary issuing / implementation authority; official GitHub Copilot conceptual documentation
- **Version / status:** Living GitHub Docs; status: current at access
- **Applicability:** Personal, repository, and organization instruction scopes, surface/client precedence rules (including GitHub.com Chat precedence vs clients that combine files without a general precedence order), PR head-branch loading, and authoring guidance.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** GitHub Docs source repository (github.com/github/docs) licenses documentation content under CC BY 4.0 and code separately under the MIT License (trademarks, logos, and third-party assets separate); prefer linking and original summaries, preserve attribution, and indicate modifications if reproducing.
- **Limitations:** Documented behavior varies across GitHub.com, IDEs, CLI, and Copilot features and notes non-deterministic model adherence.

### SRC-GITHUB-COPILOT-INSTRUCTIONS-SUPPORT

- **Title:** Support for different types of custom instructions
- **Publisher:** GitHub
- **URL:** https://docs.github.com/en/copilot/reference/custom-instructions-support
- **Class / type:** B — Primary issuing / implementation authority; official GitHub Copilot reference matrix
- **Version / status:** Living GitHub Docs; status: current at access
- **Applicability:** Feature-by-client support matrix across GitHub.com, Visual Studio Code, Visual Studio, JetBrains IDEs, Eclipse, Xcode, and Copilot CLI for repository-wide, path-specific, agent (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `REVIEW.md`), personal, and organization instructions.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** GitHub Docs source repository (github.com/github/docs) licenses documentation content under CC BY 4.0 and code separately under the MIT License (trademarks, logos, and third-party assets separate); prefer linking and original summaries, preserve attribution, and indicate modifications if reproducing.
- **Limitations:** Living feature matrix; support depends on client version, feature, and repository/organization configuration.

### SRC-AGENT-SKILLS-SPEC

- **Title:** Agent Skills Specification
- **Publisher:** Agent Skills maintainers
- **URL:** https://agentskills.io/specification
- **Class / type:** B — Primary issuing / implementation authority; open format specification
- **Version / status:** Living specification; status: current at access
- **Applicability:** Skill directory structure, SKILL.md YAML frontmatter, required and optional metadata, optional resource directories, progressive disclosure, and file-reference conventions.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** The official specification repository (github.com/agentskills/agentskills) is licensed under Apache License 2.0; verify exact notices for any material reproduced from the repository. WebCanon links to the specification and writes original workflow instructions.
- **Limitations:** The format does not guarantee that a particular agent client supports skill discovery, activation, resource loading, or every optional field.

### SRC-AGENT-SKILLS-REF

- **Title:** skills-ref Reference Library
- **Publisher:** Agent Skills maintainers
- **URL:** https://github.com/agentskills/agentskills/tree/main/skills-ref
- **Class / type:** C — Maintainer / project authority; reference validation library for the Agent Skills specification
- **Version / status:** Living reference implementation; status: current at access
- **Applicability:** CLI validation with `skills-ref validate`, reading skill properties, and generating prompt metadata from skill directories.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** Apache License 2.0. The upstream README explicitly describes the library as intended for demonstration purposes and not production use.
- **Limitations:** A successful validator run would provide format feedback only; it would not establish semantic quality, client compatibility, security, or correct use of canonical knowledge. This tool has not been run in the current phase.

### SRC-VERCEL-SKILLS-CLI

- **Title:** Skills CLI
- **Publisher:** Vercel
- **URL:** https://github.com/vercel-labs/skills
- **Class / type:** B — Primary issuing / implementation authority; open-source Skills CLI
- **Version / status:** Living open-source CLI; status: current at access
- **Applicability:** Discovering, installing, using, listing, updating, and removing Agent Skills from repositories, URLs, and local paths; supported agent targets and lockfile behavior.
- **Access date / state:** 2027-01-02 / `verified`
- **Reuse:** The upstream repository declares the MIT License; review bundled dependencies and third-party assets separately.
- **Limitations:** CLI behavior, supported agents, Node.js requirements, and lockfile semantics can change. WebCanon has not installed or invoked the CLI in this phase; distribution and installation remain a later project phase.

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
