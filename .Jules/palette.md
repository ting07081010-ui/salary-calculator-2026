# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-05-23 - Accordion/Expandable Accessibility Pattern
**Learning:** Expanding/collapsing sections (like admin configuration panels or accordions) need structural semantic linking for screen readers to convey relationship and state changes dynamically.
**Action:** Always link toggle buttons to the content container using `aria-controls` referencing an ID (generated via `useId()`), set `aria-expanded` correctly on the button, and add `aria-hidden="true"` to decorative indicator icons (like chevron up/down or functional icons).
