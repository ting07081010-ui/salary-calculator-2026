# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2024-11-20 - Accessible Header Controls & Icon Buttons
**Learning:** Icon-only buttons (like those using Lucide React icons for Home, Camera, etc.) in this app's Header lack explicit `aria-label` attributes and rely solely on `title`, which isn't reliably announced by screen readers. Furthermore, custom toggle designs using divs and buttons (like the Teacher Type selector) aren't semantically understood as exclusive radio buttons without `role="radiogroup"` and `role="radio"`.
**Action:** When implementing icon-only buttons or custom toggles, always prioritize explicit `aria-label` and correct `role`/`aria-checked` attributes. Also ensure internal SVG icons have `aria-hidden="true"` to prevent redundant screen reader announcements.
