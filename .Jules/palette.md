# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2024-06-13 - [Header Accessibility Polish]
**Learning:** Adding explicit `role="radiogroup"` to custom toggles, along with `role="radio"` and `aria-checked` bindings on buttons, drastically improves how screen readers interpret custom state switches, transforming ambiguous buttons into clear, mutually exclusive selections. Also learned to add `aria-live="polite"` on copy buttons to ensure dynamic text updates are spoken.
**Action:** Always wrap exclusive, custom multi-button toggles in `role="radiogroup"`. Bind `aria-checked` to their activation state rather than relying purely on CSS class changes. Use `aria-live` on any button whose text node dynamically signals action success without needing to change focus.
