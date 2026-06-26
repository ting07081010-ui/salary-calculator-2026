# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-05-23 - Exclusive Toggle Buttons and Inline Inputs
**Learning:** Exclusive option toggles (like Teacher Type) are visually grouped but screen readers don't know they are exclusive choices without proper roles. Inline numeric inputs without explicit labels are completely opaque to screen reader users.
**Action:** Use `role="radiogroup"` for the container and `role="radio"` with `aria-checked` for buttons in exclusive toggles. Always add `aria-label` to inline `<input>` elements that lack an explicit `<label>`.
