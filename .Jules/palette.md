## 2025-05-22 - Preventing JS variable conflicts with HTML IDs
**Learning:** In `login.html`, using a JavaScript variable name that matches an HTML element's `id` (e.g., `product_category_2`) can cause unexpected behavior or errors because browsers often expose elements with IDs as global variables, which can conflict with local script declarations.
**Action:** Use distinct names for JavaScript variables (e.g., `category2`) to avoid collisions with DOM element IDs.

## 2025-05-22 - Semantic selection buttons for data packages
**Learning:** Converting decorative `div` elements used as selectable items into semantic `<button type="button">` elements significantly improves keyboard accessibility and screen reader support without changing the visual design. Adding `aria-label` while hiding internal redundant text with `aria-hidden` provides a cleaner experience for assistive technologies.
**Action:** Always use semantic buttons for selectable UI components and provide descriptive ARIA labels that combine relevant data points (e.g., price and quota).
