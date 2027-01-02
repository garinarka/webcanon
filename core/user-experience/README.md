# User Experience Foundations

- Status: Proposed
- Maturity: `in-progress` (cross-cutting principles documented; research methods and design-system guidance pending)
- Scope: User-centered product decisions, information architecture, interaction design, content, and interface consistency
- Last reviewed: 2027-01-02

## 1. Purpose

User experience (UX) concerns the outcomes and perceptions people have while interacting with a product across its lifecycle. It is broader than visual interface styling. A polished interface can still fail if users cannot understand the product, find information, complete tasks, recover from errors, or trust what happens to their data.

## 2. Start with evidence about users and tasks

Before choosing a layout or component style:

- Identify user groups, their goals, contexts, constraints, and relevant accessibility needs.
- Separate observed user evidence from stakeholder assumptions and team opinions.
- Map important tasks and their success conditions.
- Investigate the current workflow and pain points when replacing an existing system.
- Use research methods appropriate to the question: interviews for motivations and context, observation for actual behavior, surveys for structured self-report, analytics for observed patterns, and usability testing for interaction problems.
- Recruit participants whose experience and context are relevant; do not claim universal insight from a small convenience sample.
- Record uncertainty, sampling limits, and conflicting findings.

Research methods are not interchangeable. Analytics can show where users abandon a flow but usually cannot explain why. Interviews reveal reported experience but do not prove what users actually do in every context.

## 3. Information architecture

Organize content and functionality around user mental models and tasks:

- Define content types, relationships, and ownership before designing navigation.
- Use labels that describe the destination or action in familiar language.
- Keep navigation hierarchy understandable and avoid forcing users to memorize hidden relationships.
- Provide orientation and clear ways to move between related content.
- Match information density to user needs; do not equate fewer clicks with better usability.
- Test labels and structure with representative users when navigation is important or ambiguous.

## 4. Interaction and feedback

- Map end-to-end user flows, including entry and exit points, branching edge cases, multi-step progress, and how user state is preserved across steps or interruptions.
- Make available actions and system status perceivable.
- Provide timely feedback for submitted, pending, successful, failed, and unavailable operations.
- Prevent avoidable errors and support recovery without losing user input.
- Use consistent interaction patterns where consistency helps users transfer learning.
- Distinguish destructive actions and explain their consequences.
- Do not use dark patterns, deceptive urgency, hidden costs, or consent interfaces that obstruct a genuine choice.
- Design empty, loading, partial, error, offline, and permission-denied states as first-class states.

## 5. Visual design and design systems

Visual design should support hierarchy, readability, recognition, and task completion. Favor a legible type scale, comfortable line length and spacing, sufficient contrast, and respect for user text scaling. Establish reusable tokens and components where consistency and maintenance justify them; match formal design-system investment to product scale and maintenance needs rather than adding premature overhead to small prototypes. Document component purpose, states, variants, accessibility behavior, and responsive behavior.

Typography, spacing, color, iconography, and motion should be selected for legibility and meaning, not trend alone. Do not encode information only through color or decorative shape. A design system is a maintained product interface contract, not merely a component gallery or a collection of aesthetic tokens.

## 6. UX writing and internationalization

Use concise, specific language and consistent interface terminology that helps users understand what happened and what they can do next. Prefer action labels that describe outcomes, error messages that explain recovery, and content that avoids unexplained jargon. Plan for translation, locale-specific formats, text expansion, bidirectional scripts, and culturally appropriate content where the audience requires it; avoid concatenated UI strings and culturally narrow assumptions about name, address, date, or number structures, and do not assume every user shares one language or locale.

## 7. Usability evaluation

Define task-based success criteria before testing. Observe completion, errors, hesitation, recovery, and user confidence. Combine qualitative observations with quantitative measures when useful. Report participant context, task design, sample limitations, and unresolved usability issues.

A usability test does not prove accessibility conformance, and a heuristic review does not replace observing representative users for high-impact workflows.

## 8. References

- [SRC-W3C-DESIGN-PRINCIPLES](../../sources/registry.md#src-w3c-design-principles) (user-first web platform principles only; W3C TAG Group Note for specification design, not a product UX research or design-system standard)
- [SRC-ISO-IEC-25010-2023](../../sources/registry.md#src-iso-iec-25010-2023) (Interaction capability product quality attribute)
- [Source authority matrix](../../governance/source-authority-matrix.md) (empirical UX research evidence classes)
- [Quality model and standard selection](../../quality-assurance/quality-model-and-standard-selection.md)
- [Core search visibility](../search-visibility/README.md)
- [Core accessibility guidance](../accessibility/README.md)
- [Core responsive design](../responsive-design/README.md)
