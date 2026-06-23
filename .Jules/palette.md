# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2026-06-23 - Accessible Collapsible Sections
**Learning:** Implementing collapsible or toggleable content requires proper ARIA attributes (`aria-expanded` and `aria-controls`) to communicate state to screen readers. Relying only on visual changes hides the context from assistive technologies. Furthermore, decorative icons within buttons or headings should explicitly use `aria-hidden="true"` to prevent redundant or confusing screen reader announcements.
**Action:** Whenever adding an accordion, a dropdown, or any conditionally rendered UI block linked to a toggle button, apply `aria-expanded={isExpanded}` and `aria-controls={contentId}` to the trigger, use `useId()` to generate the `contentId`, assign the ID to the content container, and ensure accompanying decorative icons have `aria-hidden="true"`.
