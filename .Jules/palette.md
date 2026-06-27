# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-06-27 - Icon Visibility & Interactive States
**Learning:** Decorative icons inside interactive elements or links can create redundant or confusing screen reader announcements if not hidden. Additionally, dynamically changing buttons (like copy/share) require `aria-live` to announce state changes properly, while loading states should use `aria-busy`.
**Action:** Always add `aria-hidden="true"` to decorative icons (e.g., `<Home className="..." aria-hidden="true" />`). For dynamic buttons, use `aria-live="polite"` to read out changes automatically, and for buttons that trigger asynchronous operations, apply `aria-busy={isLoading}` while the operation is pending.
