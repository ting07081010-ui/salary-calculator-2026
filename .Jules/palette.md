# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2026-06-10 - Collapsible Sections Accessibility
**Learning:** Collapsible sections without proper ARIA attributes leave screen reader users unaware of the content state (expanded/collapsed) and the relationship between the toggle button and the content.
**Action:** When implementing expandable/collapsible sections, always use `aria-expanded={isOpen}` on the toggle button, link the button to the content container using `aria-controls={contentId}` with a uniquely generated ID (e.g., via `useId()`), and apply `aria-hidden="true"` to any decorative icons inside the toggle.
