# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-05-20 - Header Toolbar Accessibility
**Learning:** Icon-only action buttons in main navigation headers often miss `aria-label`s, forcing screen readers to announce generic or unhelpful button text. Furthermore, dynamically disabling buttons during async operations without a loading indicator (`aria-busy`) leaves screen reader users unaware of processing state.
**Action:** Always add explicit `aria-label`s to icon-only buttons, apply `aria-hidden="true"` to decorative SVGs inside them, and utilize `aria-busy` for async actions to provide a robust and accessible navigation experience.
