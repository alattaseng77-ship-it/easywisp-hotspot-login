## 2026-07-08 - Responsive Plan Selection and Semantic Buttons
**Learning:** Package selection containers (e.g., `#price_quota`) benefit from Tailwind's `flex-wrap` and `gap-2` to handle varying plan counts gracefully across screen sizes. Using semantic `<button type="button">` with `aria-label` for selectable items improves keyboard and screen reader accessibility compared to `div` with `onclick`.
**Action:** Always wrap dynamic package lists in flex-wrap containers and use `<button>` for selectable UI elements to ensure they are discoverable and actionable by all users.

## 2026-07-08 - Unified Dynamic Rendering
**Learning:** Refactoring dynamic HTML generation into a helper function (e.g., `renderPackage`) prevents data-mapping errors and ensures consistent styling and accessibility attributes across different product categories.
**Action:** Use unified rendering helpers for list-based UI components populated from JSON data sources.
