# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2024-05-26 - Improved Header component accessibility
**Learning:** For a complex app navigation bar containing mode toggles and icon-only toolbars, combining `role="radiogroup"` with explicit `aria-checked` states significantly improves screen reader comprehension of mutually exclusive options compared to standard buttons.
**Action:** When creating segment controls or exclusive toggles, always wrap them in a `radiogroup` and use `aria-checked` rather than relying solely on visual active states.
