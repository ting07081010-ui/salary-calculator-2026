# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-05-23 - Teacher Card Accessibility
**Learning:** In complex card components like the Teacher Card, interactive controls like teacher type toggles and non-teaching hour inputs lack context for screen readers when they rely purely on visual proximity to the teacher's name.
**Action:** Use unique `aria-label`s incorporating the teacher's name (e.g., `aria-label={\`\${teacher.name} 教師類型\`}`) and apply semantic roles (`role="radiogroup"`, `role="radio"`) to custom toggle controls to clearly define their relationship and state.
