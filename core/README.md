# Global Core Knowledge

- Status: Proposed
- Maturity: `in-progress` (initial cross-cutting guidance; domain modules and verification coverage remain incomplete)
- Scope: Technology-neutral web engineering principles inherited by relevant WebCanon projects
- Last reviewed: 2027-01-02

## 1. Purpose

Global Core contains cross-cutting knowledge that remains relevant across languages, frameworks, libraries, and deployment platforms. It is the baseline layer in the [knowledge inheritance model](../docs/architecture/knowledge-inheritance.md), not a replacement for version-specific documentation or project requirements.

Core guidance must explain its applicability, distinguish requirements from recommendations, and link substantive claims to governed sources. It must not assume a particular stack, browser support matrix, jurisdiction, user population, or risk tier.

## 2. Module map

| Module | Responsibility | Current coverage |
|---|---|---|
| [Web platform](./web-platform/README.md) | Standards-oriented platform fundamentals and semantic markup | Initial |
| [Accessibility](./accessibility/README.md) | Inclusive interaction and WCAG-aware evaluation | Initial |
| [User experience](./user-experience/README.md) | User research, information architecture, interaction, content, and design systems | Initial |
| [Responsive design](./responsive-design/README.md) | Adaptation across viewports, input modes, and display conditions | Initial |
| [Performance](./performance/README.md) | User-centric performance measurement and optimization | Initial |
| [Search visibility](./search-visibility/README.md) | Crawlability, indexability, and useful search presentation | Initial |
| [Web security](./web-security/README.md) | Cross-cutting secure design and risk awareness | Initial |

These are deliberately small starting modules. Typography, UX writing, privacy, internationalization, browser compatibility, HTTP/networking, testing strategy, and observability require deeper dedicated material in later work rather than shallow placeholder pages.

## 3. Core operating principles

1. **User outcomes before implementation fashion.** Choose patterns based on user needs, constraints, and evidence, not popularity.
2. **Semantic foundations.** Prefer platform-native capabilities and meaningful document structure before adding custom behavior.
3. **Progressive enhancement.** Preserve essential content and workflows when optional scripts, network services, or advanced capabilities fail where feasible.
4. **Accessibility by design.** Include accessibility in requirements, design, implementation, and verification; do not defer it to a final automated scan.
5. **Responsive by content and context.** Adapt layout and interaction to available space, input capabilities, zoom, and user settings.
6. **Measure before optimizing.** Establish a user-relevant baseline, identify bottlenecks, and remeasure after changes.
7. **Secure defaults.** Minimize data collection, privileges, exposed functionality, and trust assumptions.
8. **Search engines are not the primary user.** Make content useful and understandable to people; apply search-specific technical practices without promising rankings.
9. **Evidence and scope.** A guideline is not proof that a target application implements it. Apply the Phase 3 [QA Control Plane](../quality-assurance/README.md) to material acceptance claims.

## 4. Applicability and inheritance

Global Core is inherited by default only where the subject applies. A command-line-only package does not inherit page-layout guidance merely because it is part of a web monorepo. A project profile may narrow optional recommendations, but it cannot override applicable law, mandatory security constraints, licensing boundaries, or WebCanon governance.

Technology modules may specialize these principles when the specialization is supported by version-matched evidence. They must state where behavior differs and must not silently contradict the core.

## 5. Guidance format

Each substantive module should identify:

- purpose, scope, maturity, and review date;
- principles and decision criteria;
- practical implementation guidance with technology-neutral examples where possible;
- common failure modes and trade-offs;
- verification methods and limitations;
- source IDs linking to the [curated source registry](../sources/registry.md) (where exact versions/status, applicability, and reuse constraints are maintained), plus claim-specific applicability or caveats where relevant;
- related modules and escalation points.

Do not turn every recommendation into a universal mandatory checklist. Select controls according to the project context and risk.

## 6. Current limitations

This is an initial knowledge baseline, not an exhaustive web engineering handbook. The modules are not yet machine-readable, automatically resolved, or validated against target applications. Some topics are intentionally deferred to later phases.

## 7. Related documents

- [System architecture](../docs/architecture/system-architecture.md)
- [Knowledge inheritance and composition](../docs/architecture/knowledge-inheritance.md)
- [AI agent execution lifecycle](../docs/workflows/agent-execution-lifecycle.md)
- [Source registry](../sources/registry.md)
- [Governance overview](../governance/README.md)
- [QA Control Plane](../quality-assurance/README.md)
