# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## $(date +%Y-%m-%d) - Header Accessibility Enhancements
**Learning:** Found an accessibility opportunity in `Header.jsx` where icon-only buttons lacked explicit labeling, decorative icons were exposed to screen readers, and state toggles were not semantically grouping their options.
**Action:** Applied `aria-hidden="true"` to SVG icons, added `aria-label`s to icon-only buttons, implemented `role="radiogroup"` with `role="radio"`/`aria-checked` for the teacher type toggle, and utilized `aria-live="polite"` for the copy status text to provide immediate auditory feedback to screen reader users when the button text changes dynamically.
