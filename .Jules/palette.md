## 2026-07-01 - [Unified Package Rendering & Async Bug Fix]
**Learning:** In projects using static HTML and async data fetching (like `$.getJSON` for `prices.json`), logic that depends on fetched variables must be contained within the callback to avoid `ReferenceError`. Additionally, using a unified rendering function for dynamic components ensures consistent accessibility (ARIA labels) and UX patterns (visual selection states).

**Action:** Wrap all configuration-dependent logic in the data fetch callback and use a single `renderItem` style function for dynamic UI elements.

## 2026-07-01 - [Visual Selection Feedback in Tailwind]
**Learning:** For selectable items like plan cards, using Tailwind's `ring` utilities (`ring-white ring-4`) provides a high-contrast, accessible way to indicate selection without shifting the layout (unlike borders).

**Action:** Use `ring-white ring-4` for selected states and ensure a common class (e.g., `package-card`) is used to manage sibling state clearing.
