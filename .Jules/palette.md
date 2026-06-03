# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-06-03 - Accessible Collapsible Sections
**Learning:** Expanding/collapsing sections need specific ARIA attributes so screen readers know their state and which content they control. Without these, visually hidden content can confuse users relying on assistive technology.
**Action:** Always use `aria-expanded` on the toggle button to indicate its state, `aria-controls` linked to the `id` of the content section it toggles, and hide purely decorative icons with `aria-hidden="true"`. Use React's `useId()` hook to guarantee unique IDs for these relationships.
