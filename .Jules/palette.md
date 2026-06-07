# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2026-06-07 - ARIA labels and attributes for Icon-only buttons and Radiogroups
**Learning:** Icon-only buttons, dynamic state buttons, and custom radio groups require proper ARIA attributes to be fully accessible to screen readers, avoiding redundant announcements and providing correct state context.
**Action:** Use `aria-label` for icon-only buttons, `aria-hidden="true"` on internal SVG components, `aria-live="polite"` on dynamic text buttons, and `role="radiogroup"` / `role="radio"` / `aria-checked` on custom exclusive toggles.
