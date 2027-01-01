# Licensing and Reuse Policy

- Status: Proposed
- Maturity: `planned` (policy baseline; no repository-wide license selected)
- Scope: Third-party reuse guardrails, attribution metadata, and inbound contribution rights
- Last reviewed: 2027-01-01

## 1. Purpose

WebCanon combines original guidance with references to standards, specifications, documentation, research, and software projects. Public availability is not permission to reproduce, modify, or redistribute material.

This is an operational policy, not legal advice. Uncertain or high-impact rights questions require qualified legal review or permission from the rights holder.

## 2. Default rule

The WebCanon repository currently has no repository-wide license. Unless a license, applicable law, or explicit permission clearly authorizes the intended use:

- link to the original source;
- write an independent summary in original language;
- quote only what is necessary and legally appropriate;
- preserve required attribution and notices;
- do not copy substantial text, tables, diagrams, code, images, or test suites;
- record reuse permission as `unknown` until verified.

This policy does not grant a license to WebCanon or third-party contents.

## 3. Separate authority from permission

Technical authority and copyright permission are separate. A source can be authoritative while its text or assets remain protected. Before reuse, identify the exact material, rights holder, applicable license/notice, permitted actions, obligations, and any embedded third-party material. If scope or permission is unclear, do not redistribute it.

## 4. Default handling by material type

| Material | Default handling |
|---|---|
| Standards/specifications | Cite and link; write original summaries; do not reproduce paywalled normative text |
| Vendor documentation | Link and summarize; reuse snippets/assets only under applicable terms |
| Openly licensed documentation | Follow exact license, attribution, modification, and share-alike terms |
| Open-source code | Verify exact repository/file license, notices, and compatibility before adapting |
| Research papers | Cite and link to lawful access; do not reproduce substantial text, figures, or tables without permission |
| Community posts | Treat as copyrighted unless clear license/permission; prefer factual paraphrase and link |
| AI-generated material | Treat as unverified for provenance; independently validate and do not launder unattributed expression |
| Logos, trademarks, screenshots, images | Check relevant copyright, trademark, and usage terms |

## 5. Attribution and license metadata

Where applicable, record title, creator/rights holder, source URL, license name/version/canonical URL, copyright notice, modification indication, access date, and exact files/portions covered.

Creative Commons attribution commonly uses Title, Author, Source, License (TASL), but the legal code controls. CC BY 4.0 permits sharing and adaptation, including commercial use, subject to its terms. CC BY-ND and CC BY-NC-ND restrict sharing adapted material; non-commercial variants restrict commercial use. CC licenses are not interchangeable.

Use SPDX identifiers/expressions where appropriate. An identifier is metadata, not a substitute for reviewing the actual license, file-level exceptions, or compatibility.

## 6. Special care

- **ISO/IEC:** standards are copyrighted publications. Use official metadata/abstracts; do not reproduce normative clauses or paid text.
- **W3C:** check the document license and notice on the exact work; different document, software, and test-suite categories may have different terms.
- **NIST:** NIST says its publications are generally public domain in the United States as federal government publications. Do not generalize this to every hosted asset, third-party contribution, logo, or separate-notice item; verify the specific work and jurisdiction.
- Free-to-read, normative, or publicly hosted does not itself grant redistribution rights.

## 7. Contributor and inbound rights

Contributors must confirm that they created submitted material or hold sufficient rights to contribute it to WebCanon, and must disclose any third-party material together with its applicable license terms. Establish a repository license, contribution terms, and inbound-rights model before accepting broad external contributions or distributing substantial knowledge packages. Contributors cannot relicense third-party content on its owner's behalf.

## 8. License decision remains open

The repository-wide license for original documentation, code, generated skills, and tooling remains undecided. These may have different requirements. Do not add a generic LICENSE file or claim a project-wide license until maintainers choose and document the model in an ADR.

## 9. References

- [CC BY 4.0 legal code](https://creativecommons.org/licenses/by/4.0/legalcode)
- [Creative Commons licensing considerations](https://creativecommons.org/share-your-work/licensing-considerations/version4/)
- [SPDX License List](https://spdx.org/licenses/)
- [W3C copyright and licensing](https://www.w3.org/copyright/)
- [W3C intellectual rights FAQ](https://www.w3.org/copyright/intellectual-rights/)
- [NIST Research Library FAQ](https://www.nist.gov/nist-research-library/library-faqs)
- [OWASP Project Policy](https://owasp.org/policy/project)

## 10. Related documents

- [Source verification](./source-verification-policy.md)
- [Source authority matrix](./source-authority-matrix.md)
- [Conflict resolution policy](./conflict-resolution-policy.md)
- [Curated source registry](../sources/registry.md)
- [ADR 0003](../docs/decisions/0003-source-governance-and-provenance.md)
