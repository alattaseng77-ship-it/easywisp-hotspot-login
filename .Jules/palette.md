## 2025-05-14 - Visual feedback and accessibility for plan selection
**Learning:** Using non-semantic elements (like `div`) for interactive components hinders keyboard navigation and screen reader support. Providing visual feedback (like Tailwind rings) on selection is crucial for user orientation in single-page interactions.
**Action:** Always use `<button type="button">` for selectable items and implement a clear visual "selected" state. Ensure all inputs have associated `<label>` elements, even if visually hidden with `sr-only`.

## 2025-05-14 - Global variable name conflicts
**Learning:** Browser environments expose HTML elements with IDs as global variables. Defining JavaScript variables with the same name (e.g., `product_category_2`) can lead to subtle bugs or runtime errors when trying to use array methods like `.map()` on what is actually a DOM element.
**Action:** Prefix or shorten local variable names in scripts to avoid shadowing global DOM element references.
