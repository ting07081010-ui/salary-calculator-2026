# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-06-02 - Dynamic Text and Exclusive Options Accessibility
**Learning:** For buttons with dynamic text (like "Share" -> "Copied"), applying a static `aria-label` or `title` shadows the text, preventing screen readers from announcing state changes. Furthermore, custom exclusive options (like Teacher Type toggles) require semantic grouping (`role="radiogroup"`) and state indicators (`role="radio"`, `aria-checked`) to communicate their mutually exclusive nature.
**Action:** Use `aria-live="polite"` instead of static labels for buttons with dynamic text, and apply proper radiogroup roles for exclusive UI toggles. Ensure all internal decorative icons use `aria-hidden="true"`.
