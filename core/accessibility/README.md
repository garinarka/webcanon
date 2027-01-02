# Web Accessibility

- Status: Proposed
- Maturity: `in-progress` (baseline guidance documented; detailed pattern and test coverage pending)
- Scope: Inclusive web content and interaction across devices, input modes, and assistive technologies
- Last reviewed: 2027-01-02

## 1. Purpose

Accessibility is a product quality concern that affects whether people can perceive, understand, navigate, and operate a web experience. It belongs in discovery, requirements, information architecture, design, content, implementation, and verification.

Use WCAG 2.2 as the current published W3C baseline unless a project requirement, jurisdiction, contract, or compatibility target specifies another version. WCAG is technology-neutral; use its supporting documents and platform-specific guidance to translate criteria into implementation and evaluation.

## 2. Four principles

Organize accessibility work around the WCAG principles:

- **Perceivable:** information and interface components must be presentable to users in ways they can perceive.
- **Operable:** interface components and navigation must be operable.
- **Understandable:** information and operation must be understandable and predictable.
- **Robust:** content must be interpreted reliably by user agents, including assistive technologies.

These principles guide analysis; conformance is determined by the applicable success criteria and conformance requirements, not by a subjective impression that a page feels accessible.

## 3. Baseline design and implementation practices

- Use semantic HTML and native controls where possible.
- Ensure keyboard access, visible focus, logical focus order, and no keyboard traps.
- Provide meaningful labels, instructions, status messages, and error recovery.
- Maintain sufficient text and non-text contrast under the applicable criteria.
- Do not rely on color, sound, position, or animation alone to communicate meaning.
- Support zoom, text resizing, reflow, orientation, and responsive layouts.
- Provide text alternatives and captions/transcripts appropriate to media purpose.
- Give controls accessible names and expose their state and relationships.
- Respect reduced-motion preferences and avoid content that creates avoidable seizure or vestibular risks.
- Consider touch target size, dragging alternatives, authentication usability, and consistent help where applicable to WCAG 2.2.

This is a starting set of practices, not a substitute for reviewing the complete success criteria applicable to the product.

## 4. Evaluation model

Use multiple methods proportionate to scope and risk:

1. Automated checks for detectable structural and programmatic issues.
2. Manual keyboard evaluation of all important workflows.
3. Inspection of semantics, names, roles, values, focus, and dynamic announcements.
4. Zoom, reflow, contrast, and responsive checks.
5. Assistive-technology evaluation on representative target combinations.
6. Content review for plain language, meaningful alternatives, and understandable errors.
7. User research with disabled participants where feasible and appropriate.

Automated scans alone cannot establish WCAG conformance. Sampling, exclusions, tested pages and processes, versions, tools, and limitations must be recorded.

## 5. Claims and obligations

Do not claim that a site is "fully accessible" based on a scan or a small sample. A WCAG conformance claim must follow WCAG's conformance requirements and identify version, level, full pages and processes covered, evaluation date, and methodology. Legal applicability varies by jurisdiction and context; do not infer legal compliance from technical checks.

## 6. References

- [SRC-W3C-WCAG22](../../sources/registry.md#src-w3c-wcag22)
- [SRC-W3C-WAI-WCAG-OVERVIEW](../../sources/registry.md#src-w3c-wai-wcag-overview)
- [SRC-MDN-HTML-SEMANTICS](../../sources/registry.md#src-mdn-html-semantics)
- [QA compliance claims policy](../../quality-assurance/compliance-claims-policy.md)
- [QA verification evidence policy](../../quality-assurance/verification-evidence-policy.md)
