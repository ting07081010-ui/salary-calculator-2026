# Palette's Journal

A collection of critical UX and Accessibility learnings.

## 2024-05-23 - Unique Labels in Lists
**Learning:** Screen readers announce controls by their accessible name. In lists of identical items (like class cards), generic labels like "Delete" or "Hours" become ambiguous ("Delete what?").
**Action:** Always append a unique identifier (like index or ID) to `aria-label` for controls in list items (e.g., "Delete Class 1").

## 2024-06-28 - Header Accessibility
**Learning:** Icon-only action buttons and navigation links often lack context for screen readers. Using `aria-label` provides this context, while `aria-hidden="true"` on the enclosed SVGs prevents redundant announcements. For toggle groups, `role="radiogroup"` and `role="radio"` with `aria-checked` accurately convey the exclusive selection state. Dynamic text changes (like a copy button switching from "Share" to "Copied") should not be overridden by a static `aria-label`, but rather should use `aria-live="polite"` so screen readers can announce the changing text naturally.
**Action:** Apply `aria-label` to links and buttons that lack visible text, add `aria-hidden="true"` to their internal SVGs, use radio roles for exclusive toggles, and prefer `aria-live` over static labels for elements with dynamic text.
