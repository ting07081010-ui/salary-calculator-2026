# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2026-05-22 - Missing ARIA Semantics on Global Header Elements
**Learning:** Icon-only navigation links (Home) and critical action buttons (Export, Print) in the main header lack explicit `aria-label` attributes and properly hidden SVGs, causing poor screen reader experiences. Exclusive option toggles (Teacher Type) also lack proper `role="radiogroup"` and `aria-checked` states.
**Action:** Always apply explicit ARIA labels and `aria-hidden="true"` on SVGs within icon-only buttons. Use `role="radiogroup"` and `role="radio"` with `aria-checked` for exclusive toggle UI patterns.
