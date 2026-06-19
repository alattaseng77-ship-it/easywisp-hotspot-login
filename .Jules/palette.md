## 2025-05-14 - Semantic Selection and Visual Feedback

**Learning:** Using non-semantic `div` elements for selection items prevents keyboard navigation and screen reader access. Additionally, the lack of visual feedback on selected items makes it difficult for users to confirm their choice. Multiple `autofocus` attributes on a single page cause unpredictable behavior.

**Action:** Always use `<button type="button">` for selectable items. Implement visual selection states using utility classes like `ring-white` and `ring-4`. Ensure each interactive element has a clear, descriptive `aria-label` when the internal text is complex or redundant. Strictly limit `autofocus` to the primary input on the page.
