# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-05-30 - Exclusive Option Toggles & Icon Buttons
**Learning:** Exclusive option toggles (like Teacher Type) require `role="radiogroup"` on the container and `role="radio"` with `aria-checked` on the buttons for screen readers to properly interpret the mutual exclusivity. Also, icon-only buttons need explicit `aria-label`s, with `aria-hidden="true"` applied to their inner SVG elements (e.g. Lucide icons) to avoid redundant readouts. Standalone input fields like "PT Hours" need `aria-label`s to give context when they are detached from `<label>` tags.
**Action:** Use `role="radiogroup"` + `role="radio"` and `aria-checked` for exclusive state toggles instead of standard buttons. Always set explicit `aria-label` on icon-only buttons and hide the inner SVG. Provide `aria-label` for detached inputs.
