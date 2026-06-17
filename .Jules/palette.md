# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2026-06-17 - Explicit ARIA Labels vs Title Attributes\n**Learning:** Relying solely on `title` attributes for icon-only buttons is insufficient for accessibility, as screen readers may inconsistently announce them or ignore them entirely depending on user settings. Furthermore, visible interactive text updates (like a 'Share' button changing to 'Copied') should use `aria-live` rather than static `aria-label`s to ensure dynamic announcements without shadowing the visible text.\n**Action:** Always prefer explicit `aria-label` attributes for static icon-only controls, and use `aria-live` regions (with `aria-hidden` icons) for controls that provide dynamic, visible text feedback.
