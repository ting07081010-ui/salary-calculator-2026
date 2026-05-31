# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2024-05-31 - SettingsSection Accordion Accessibility
**Learning:** Reusable accordion/disclosure components (`SettingsSection.jsx`) used multiple times on a single page need dynamic IDs (via `useId()`) for proper `aria-controls` bindings to prevent ID collisions, while also tracking `aria-expanded` and hiding decorative chevron/icon elements with `aria-hidden="true"`.
**Action:** When creating or modifying wrapper components that toggle content visibility, always ensure dynamic unique IDs are used for the `aria-controls` and `id` mapping, and explicitly set `aria-expanded`.
