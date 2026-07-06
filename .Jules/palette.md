## 2026-07-06 - Accessible and Intuitive Plan Selection

**Learning:** When using circular or complex visual cards for selection, non-semantic `div` elements prevent keyboard navigation and lack proper role identification for screen readers. Using semantic `<button type="button">` with `aria-label` provides a robust accessible experience while maintaining the intended visual design.

**Action:** Use a `renderPackage` helper to generate semantic `<button>` elements for selectable items, and implement visual selection states using Tailwind's `ring` utilities via a unified `dvalue(el, value)` handler.
