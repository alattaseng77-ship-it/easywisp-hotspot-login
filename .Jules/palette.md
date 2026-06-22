## 2025-05-14 - Visual Feedback for Selection
**Learning:** In interactive layouts with multiple selectable items (like data packages), providing immediate visual feedback on the selected item is crucial for orientation. Using Tailwind's `ring` utilities is an effective and non-disruptive way to highlight selection without affecting layout dimensions.
**Action:** Always ensure selectable cards or buttons have a distinct "selected" state, preferably using `ring` or `border` overlays.

## 2025-05-14 - Semantic Selection Elements
**Learning:** Using `<div>` with `onclick` for selectable items is an accessibility anti-pattern. Switching to `<button type="button">` with `aria-label` provides better keyboard support and screen reader context out of the box.
**Action:** Prefer semantic `<button>` elements for all selectable items and interactive controls.
