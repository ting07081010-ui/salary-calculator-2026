# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2026-06-18 - Exclusive Toggles vs Standard Buttons
**Learning:** When styling non-standard controls like exclusive 'Teacher Type' option buttons, screen readers cannot distinguish them from standard state toggles without proper semantics.
**Action:** Always implement exclusive option toggles using `role="radiogroup"` for the container and `role="radio"` with `aria-checked` for the buttons.
