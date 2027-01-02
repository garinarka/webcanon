# Responsive Design

- Status: Proposed
- Maturity: `in-progress` (baseline principles documented; detailed layout recipes and compatibility matrix pending)
- Scope: Adaptation of web content and interaction to varied viewports, input modes, and display conditions
- Last reviewed: 2027-01-02

## 1. Purpose

Responsive design is not simply shrinking a desktop layout to fit a phone. It is the practice of making content and tasks usable across changing viewport sizes, zoom levels, input capabilities, orientations, and user preferences.

## 2. Design principles

- Start with content hierarchy and essential tasks, then choose layout behavior.
- Let breakpoints respond to content pressure and layout failure, not device-brand categories.
- Prefer fluid sizing and resilient layout primitives where appropriate; use fixed dimensions only when the content or interaction requires them.
- Prevent horizontal scrolling for ordinary page content at narrow widths, while allowing legitimate exceptions such as wide data tables with an accessible alternative.
- Preserve reading order and interaction order when layout changes.
- Do not disable user zooming or pinch-to-zoom (for example, do not set `user-scalable=no` or a restrictive `maximum-scale` in viewport metadata).
- Support browser zoom, reflow at narrow widths and high zoom, and independent text resizing without loss of content or functionality.
- Do not infer input capability solely from viewport width: small viewports may be operated with keyboards, and large displays may use touch, styluses, or mixed input modes. Ensure adequate target size and spacing for touch and imprecise pointers.
- Avoid hover-only actions and ensure touch and keyboard alternatives exist.
- Ensure sticky or fixed headers, banners, and overlays do not obscure focused elements, and ensure collapsed or off-canvas navigation and horizontal scroll containers (such as wide tables or diagrams) remain keyboard-accessible with clear accessible names and states.
- Respect orientation and reduced-motion preferences; do not lock orientation without a compelling, accessible reason.
- Test real content, long labels, localization expansion, empty states, and validation messages—not only ideal placeholder text.

## 3. Implementation considerations

Use viewport configuration appropriate to the target platform without restricting user scaling. Build layouts with flexible grids, intrinsic sizing, relative units, and media/container queries where supported. Apply viewport-based typography carefully—bare viewport-width font sizing without clamping or a relative base can defeat browser zoom. Images and embedded media should adapt without distortion or unexpected overflow. Do not hide essential content solely to make a narrow layout appear cleaner.

Mobile-first development can be a useful workflow when constraints justify it, but it is not a universal requirement. Choose the implementation sequence that best exposes content and interaction constraints early.

## 4. Verification

Evaluate representative viewport widths, portrait and landscape where relevant, browser zoom and text resizing, keyboard navigation, touch interaction, and content extremes. Include responsive variations in accessibility evaluation; a page does not conform if a responsive presentation breaks applicable criteria.

## 5. References

- [SRC-W3C-CSS-SNAPSHOT-2026](../../sources/registry.md#src-w3c-css-snapshot-2026)
- [SRC-W3C-WCAG22](../../sources/registry.md#src-w3c-wcag22)
- [SRC-WHATWG-HTML](../../sources/registry.md#src-whatwg-html)
- [Core accessibility guidance](../accessibility/README.md)
