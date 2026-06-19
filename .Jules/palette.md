# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-06-25 - Informative vs Decorative Icons in Icon-Only Buttons
**Learning:** For icon-only buttons, relying solely on the `title` attribute is insufficient for screen readers. The `title` provides a tooltip on hover, but an explicit `aria-label` ensures the action is always announced correctly. Furthermore, nested SVGs (like Lucide React components) must have `aria-hidden="true"` added explicitly to prevent screen readers from redundantly announcing the SVG structure itself after the button label.
**Action:** Always add `aria-label` to the parent `<button>` or `<a>` element of an icon-only control, and apply `aria-hidden="true"` to the internal icon to keep the accessibility tree clean.
