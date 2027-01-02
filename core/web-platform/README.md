# Web Platform Fundamentals

- Status: Proposed
- Maturity: `in-progress` (foundational principles documented; detailed HTML, CSS, JavaScript, HTTP, and browser modules pending)
- Scope: Technology-neutral orientation to the browser-based web platform
- Last reviewed: 2027-01-02

## 1. Platform model

A web application is delivered through a system of cooperating components: user agents (typically browsers), document and resource formats, scripting environments, network protocols, servers, and sometimes intermediary services. No single framework defines the whole platform.

Distinguish at least these layers:

- **Document structure and semantics:** primarily HTML.
- **Presentation:** primarily CSS.
- **Behavior:** JavaScript and browser APIs.
- **Transport and resource delivery:** HTTP and related protocols.
- **Execution environment:** browser engines, operating systems, devices, and assistive technologies.
- **Application services:** server-side code, APIs, storage, identity, and external dependencies.

The layers interact, but responsibilities should remain understandable. A framework abstraction does not erase the behavior or constraints of the underlying platform.

## 2. Baseline principles

- Prefer standards-based browser capabilities where they meet the requirement.
- Use native HTML elements before recreating equivalent behavior with generic elements and scripts.
- Keep content, presentation, and behavior conceptually separated even when a framework colocates source files.
- Treat browser support as an explicit project requirement; verify actual support and fallback behavior instead of assuming uniform implementation.
- Design for network delay, partial failure, interrupted requests, and unavailable optional services.
- Preserve meaningful content and essential tasks when JavaScript enhancement fails where the product architecture permits.
- Respect user preferences and platform settings, including reduced motion, zoom, text resizing, and input modality.
- Treat client-side validation and visibility as usability aids, never as security boundaries.

## 3. Standards and documentation

Web platform specifications span multiple standards bodies: WHATWG for HTML, DOM, and Fetch; W3C for CSS, ARIA, and WCAG; Ecma/TC39 for ECMAScript; and IETF for HTTP and URI semantics. Check each document's status: a W3C Recommendation, a W3C Group Note (informative/non-normative, such as CSS Snapshot or TAG Web Platform Design Principles), a Working Draft, and a community tutorial do not have identical authority.

MDN is a useful explanatory reference and learning resource, but for normative behavior resolve ambiguity against the responsible specification and browser implementation evidence. Framework documentation is appropriate for framework-specific behavior, not for redefining web platform semantics.

## 4. Practical review questions

1. Does the document structure express the content's meaning?
2. Are native browser controls and semantics used appropriately?
3. Are network and runtime failure states considered?
4. Are supported browsers and devices based on an explicit target matrix?
5. Do essential interactions work with keyboard and assistive technology?
6. Are scripts, third-party resources, and permissions limited to what is needed?
7. Are platform-specific assumptions documented and tested?

## 5. Boundaries

This module does not specify a complete browser compatibility policy, JavaScript language guide, HTTP protocol guide, or framework implementation. Those require separate modules with versioned references. For element-level markup and document structure guidance, see [Semantic HTML and document structure](./semantic-html.md).

## 6. References

- [Semantic HTML and document structure](./semantic-html.md)
- [SRC-WHATWG-HTML](../../sources/registry.md#src-whatwg-html)
- [SRC-W3C-WEB-STANDARDS](../../sources/registry.md#src-w3c-web-standards)
- [SRC-MDN-HTML-SEMANTICS](../../sources/registry.md#src-mdn-html-semantics)
- [SRC-W3C-CSS-SNAPSHOT-2026](../../sources/registry.md#src-w3c-css-snapshot-2026)
- [SRC-W3C-DESIGN-PRINCIPLES](../../sources/registry.md#src-w3c-design-principles)
