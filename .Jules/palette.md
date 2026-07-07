# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2025-07-07 - Dynamic Button Text Accessibility
**Learning:** Adding a static `aria-label` to buttons that update their visible text dynamically (e.g., a copy button going from "Share" to "Copied") shadows the text update, causing screen readers to ignore the state change.
**Action:** Instead of a static `aria-label`, use `aria-live="polite"` on the button element (or a wrapper) so that screen readers dynamically announce the state change based on the updated visible text.
