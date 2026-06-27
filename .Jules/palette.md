# Palette's UX/Accessibility Journal - easyWiSP Hotspot

## 2025-05-15 - Initial Audit
**Learning:** The package selection UI uses non-semantic `div` elements with `onclick` handlers, lacks visual selection feedback, and has multiple `autofocus` attributes. The rendering logic for `product_category_2` is also broken.
**Action:** Refactor package selection to use `<button>`, add visual feedback for selection, fix input labels and autofocus, and repair the rendering logic.
