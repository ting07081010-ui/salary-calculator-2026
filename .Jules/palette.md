# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-05-24 - Interactive Component ARIA Attributes
**Learning:** Icon-only buttons require explicit `aria-label` on the parent and `aria-hidden="true"` on the internal icon to prevent redundant announcements. Buttons with text that changes dynamically based on state (like "Share" -> "Copied") benefit from `aria-live="polite"` to announce the text changes. The `aria-busy` attribute effectively communicates a component's loading or processing state, while exclusive toggles mapping to a single state variable correctly utilize `role="radiogroup"` and `role="radio"` with `aria-checked` to reflect exclusivity rather than individual toggles.
**Action:** Always apply explicit ARIA descriptions for icon-only actions and state changes. Use `aria-hidden` to hide decorative or redundant internal icons when the wrapper provides the label.
