# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2026-07-04 - Accessible Dynamic Action Buttons\n**Learning:** When buttons like 'Copy Link' dynamically update their text on click (e.g. 'Share' -> 'Copied'), assigning a static `aria-label` can mask the updated state for screen readers. In these cases, it's better to use `aria-live="polite"` on the button container and apply `aria-hidden="true"` to the accompanying decorative icons.\n**Action:** Use `aria-live` instead of static `aria-label` on icon+text buttons that have dynamic success states to ensure assistive tech announces state changes natively.
