# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-05-23 - Tooltips vs. ARIA Labels
**Learning:** While replacing `title` attributes with `aria-label` improves screen reader experiences, it accidentally removes the native browser tooltip on hover for sighted mouse users. This creates a UX regression for icon-only buttons ("mystery meat navigation").
**Action:** When adding `aria-label` to icon-only buttons for accessibility, always retain or add the `title` attribute so sighted users continue to get hover tooltips.
