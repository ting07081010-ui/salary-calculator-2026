# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2026-05-29 - Unique Labels in Dynamic Cards
**Learning:** When generating interactive cards dynamically from data (like Teacher Cards), controls such as inputs or delete buttons must include the item's specific data attribute (e.g., the teacher's name) in their `aria-label` to avoid confusing screen reader users with duplicate identical generic labels.
**Action:** Always append identifying data (like `teacher.name`) to `aria-label` for inline inputs, toggle groups, and icon-only buttons inside dynamic card components.
