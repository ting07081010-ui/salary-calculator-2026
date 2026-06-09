# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").
## 2024-03-24 - Interactive Elements as Links
**Learning:** In the Header component, elements that look and act like buttons (like the Home button) are sometimes implemented as anchor (`<a>`) tags. This requires using `page.get_by_role('link')` in Playwright UI tests instead of `page.get_by_role('button')`, which can otherwise cause test timeouts when trying to simulate interactions.
**Action:** When writing Playwright UI tests for this application, always inspect the underlying DOM element for interactive controls rather than relying purely on visual appearance to determine whether to locate by `link` or `button`.
