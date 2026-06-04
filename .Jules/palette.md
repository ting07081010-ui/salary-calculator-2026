# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-06-04 - Unique Labels for Nested Controls
**Learning:** In nested lists of complex items (like classes inside a teacher card), generic text like "Remove" becomes ambiguous for screen reader users ("Remove what?").
**Action:** Always provide specific context by appending a unique identifier (like the item ID or name) to the `aria-label` attribute of controls within list items, even if the button has visible text.
