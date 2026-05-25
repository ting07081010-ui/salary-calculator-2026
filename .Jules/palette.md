# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-05-24 - Dynamic `aria-busy` and `aria-hidden` in SVG Buttons
**Learning:** When using Lucide React (or other SVG icons) inside interactive elements like buttons, screen readers can sometimes redundantly announce the SVG unless explicitly hidden with `aria-hidden="true"`. Furthermore, communicating async loading states (like generating images) via an animated icon is visual-only; screen readers need dynamic ARIA states like `aria-busy={isLoading}`.
**Action:** Always add `aria-hidden="true"` to icon-only SVG components when they are nested inside elements that have an explicit `aria-label`. Use `aria-busy={state}` dynamically to communicate loading changes to assistive tech.
