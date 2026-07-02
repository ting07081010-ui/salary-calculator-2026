# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-07-02 - Header Component Accessibility Improvements
**Learning:** Found an accessibility issue pattern specific to this app's components, where icon-only buttons (export, print, etc.) lacked `aria-label`s, decorative icons inside those buttons lacked `aria-hidden="true"`, exclusive toggles lacked the proper `radiogroup`/`radio` role semantics with `aria-checked`, and the dynamic state button (Copy Link) lacked an `aria-live` region.
**Action:** When implementing icon-only buttons or links, always use explicit `aria-label` attributes. Add `aria-hidden="true"` to decorative `<svg>` elements. Use `role="radiogroup"` and `role="radio"` with `aria-checked` for exclusive toggles to properly identify them to screen readers. For buttons with dynamic text, add `aria-live="polite"`.
