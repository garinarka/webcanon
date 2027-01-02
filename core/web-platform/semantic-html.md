# Semantic HTML and Document Structure

- Status: Proposed
- Maturity: `in-progress` (initial guidance; detailed element and form patterns pending)
- Scope: Technology-neutral HTML semantics, document structure, and native interaction
- Last reviewed: 2027-01-02

## 1. Principle

HTML should communicate the structure and meaning of content, not merely provide boxes for visual styling. Semantic markup gives browsers, assistive technologies, search systems, and other tools information that cannot reliably be inferred from appearance alone.

## 2. Authoring guidance

- Declare standards mode (`<!DOCTYPE html>`), character encoding, a descriptive page `<title>`, and the document language (`lang` on `<html>`, and on inline passages in another language where relevant) so browsers, assistive technologies, and translation tools interpret content accurately.
- Use elements according to their meaning and documented content model.
- Give each page a clear primary heading and organize sections with a logical heading hierarchy. Do not choose heading levels only to obtain a desired font size.
- Use landmarks such as `header`, `nav`, `main`, `aside`, and `footer` where their semantics match the page structure. Keep at most one visible `main` per document, and note that `header` and `footer` act as page-level landmarks only when scoped to the document body rather than nested inside sectioning elements.
- Use `<a href>` links for navigation to a URL or resource (an `a` element without `href` is a placeholder, not an interactive link) and `<button>` elements for actions in the current interface.
- Use native form controls with programmatically associated labels, clear instructions, and actionable error messages.
- Use lists for groups of related items and tables for tabular data, with appropriate headers and associations.
- Provide text alternatives for informative images; decorative images should not create redundant announcements.
- Use native disclosure, dialog, and other platform elements when their behavior fits, while verifying support and accessibility in the target environment.
- Avoid redundant ARIA. Prefer correct native HTML; ARIA changes accessibility semantics but does not supply missing keyboard behavior or interaction logic.

## 3. Interaction and state

Native controls provide expected keyboard, focus, and platform behavior. When custom widgets are necessary, define their keyboard model, focus management, accessible name, role, state, and announcements before implementation. Test the resulting behavior with keyboard and assistive technologies.

Do not hide important instructions or errors solely in color, hover states, placeholders, or visual position. Keep labels and status information available to users who do not perceive the visual layout.

## 4. Common anti-patterns

- Clickable `div` or `span` elements used instead of buttons or links.
- Heading elements selected for visual size rather than document hierarchy.
- Placeholder text used as the only field label.
- Images without appropriate text alternatives.
- Tables used for page layout.
- ARIA attributes added to compensate for incorrect native elements without implementing required behavior.
- Interactive controls that cannot be reached or operated by keyboard.

## 5. Verification

Review the DOM and rendered accessibility tree, navigate the complete workflow with a keyboard, inspect focus visibility and order, test forms with invalid and valid values, and use assistive technology appropriate to the target platform. Automated HTML and accessibility tools can reveal some defects but cannot determine whether content semantics or alternative text are meaningful in context.

## 6. References

- [Web platform fundamentals](./README.md)
- [Core accessibility guidance](../accessibility/README.md)
- [SRC-WHATWG-HTML](../../sources/registry.md#src-whatwg-html)
- [SRC-MDN-HTML-SEMANTICS](../../sources/registry.md#src-mdn-html-semantics)
- [SRC-W3C-WCAG22](../../sources/registry.md#src-w3c-wcag22)
