# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2026-06-06 - Header Component ARIA Enhancement
**Learning:** Found an accessibility pattern where icon-only action buttons (e.g., share, export) in a flex toolbar lacked explicit ARIA labels and had screen readers incorrectly parsing the SVG code. Also, custom exclusive toggles (like "正職" vs "PT") weren't communicating their state correctly without explicit `role="radiogroup"` and `aria-checked`.
**Action:** Applied a reusable pattern to `Header.jsx`: ensuring all icon-only buttons receive an `aria-label`, inner SVGs are marked `aria-hidden="true"`, exclusive toggles are wrapped in a radiogroup, and async state changes (like copying a link) use `aria-live="polite"`. Next time, apply this radiogroup approach to any exclusive segmented control.
