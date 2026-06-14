# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-06-14 - Accessible Expanding Sections
**Learning:** For expanding/collapsing sections (like accordions or config panels), screen readers need context on state and what element is being controlled. Decorative elements within toggles can cause redundant readouts.
**Action:** Always add `aria-expanded={isOpen}` and `aria-controls={contentId}` to the toggle button, with `id={contentId}` on the content container (using React's `useId()` for uniqueness). Add `aria-hidden="true"` to any purely decorative icons within the toggle button.
