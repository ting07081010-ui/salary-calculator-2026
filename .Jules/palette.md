# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2023-10-27 - Header Controls Accessibility Improvements
**Learning:** Exclusive toggles (like Teacher Type) should be implemented using `role="radiogroup"` and `role="radio"` with `aria-checked` to communicate state clearly to screen readers, instead of standard buttons. When a button contains text that updates dynamically based on state (like a Copy button changing to "Copied"), applying `aria-live="polite"` on the button ensures screen readers announce the state change without needing a static `aria-label` which would shadow the text. Also, decorative/icon-only elements inside buttons should have `aria-hidden="true"` while the parent element carries the `aria-label`.
**Action:** When creating exclusive toggle buttons in the future, use the radio group pattern. When creating interactive state-changing buttons, rely on `aria-live` to communicate text changes dynamically.
