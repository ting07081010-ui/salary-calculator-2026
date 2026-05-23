# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2025-05-23 - Improve Header component accessibility
**Learning:** Found multiple icon-only interactive elements in `Header.jsx` that were missing `aria-label` or had visible SVG icons that were not hidden from screen readers. Additionally, the Teacher Type mode toggle was implemented as two standard buttons but functions logically as an exclusive choice. Finally, the "export to image" button triggers an async action with visual pulse feedback, but did not communicate this state to assistive technology.
**Action:** Applied `aria-label` to all icon-only buttons, `aria-hidden="true"` to decorative SVGs, `aria-busy` for async loading states, and mapped the exclusive toggles correctly to `role="radiogroup"` and `role="radio"` with `aria-checked`.
