# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-05-24 - Screen Reader Support for Export Controls
**Learning:** Icon-only utility buttons and state-toggles are often unannounced by screen readers if they only use \`title\` for sighted users. Toggles like Teacher Type need radiogroup semantics.
**Action:** Add \`aria-label\`, \`aria-hidden="true"\` on SVGs, \`aria-live="polite"\` for text-changing buttons, and \`role="radiogroup"\` for exclusive toggles.
