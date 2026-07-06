# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-07-06 - Header and Action Buttons ARIA Attributes
**Learning:** Icon-only buttons with `title` attributes still need explicit `aria-label` for screen reader users, and their inner SVG elements must be marked with `aria-hidden="true"` to prevent redundant announcements. Also, buttons whose content dynamically changes (e.g., Copy button changing from "Share" to "Copied") benefit from `aria-live="polite"` so state updates are announced properly.
**Action:** Always ensure all icon-only interactive elements possess both screen-reader labels (`aria-label`) and visual tooltips (`title`), and hide their decorative internal SVGs. Apply `aria-live="polite"` to buttons where the status or text dynamically updates after user interaction.
