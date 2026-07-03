# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2024-07-03 - Header Toggles and Dynamic States
**Learning:** Exclusive options presented visually as button groups (like Teacher Type) are poorly interpreted by screen readers without proper grouping. Furthermore, dynamically updating icon buttons (like "Copied!" vs "Share") lose context if they lack `aria-live`.
**Action:** Always implement exclusive option toggles with `role="radiogroup"` on the container and `role="radio"` with `aria-checked` on the options. For buttons whose text or state changes dynamically without a page reload, use `aria-live="polite"` so the change is announced smoothly.
