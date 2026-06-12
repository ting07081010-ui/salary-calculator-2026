## 2024-06-12 - Header Accessibility Improvements
**Learning:** Using `aria-live="polite"` is an excellent way to handle copy button state changes dynamically without shadowing visible text with a static `aria-label`. Additionally, when building custom exclusive toggles, applying `role="radiogroup"` and `role="radio"` properly communicates the UI metaphor to screen readers, which is far better than generic `aria-pressed`.
**Action:** Apply these patterns to all future custom toggles and dynamically updating state buttons within the application.
