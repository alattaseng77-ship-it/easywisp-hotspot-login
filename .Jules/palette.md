## 2025-05-15 - Improving Package Selection Accessibility and Feedback

**Learning:** Using semantic `<button>` elements instead of `<div>` for selectable items significantly improves keyboard accessibility and ensures predictable interaction patterns. Additionally, avoiding ID/variable name conflicts (like `product_category_2`) prevents subtle runtime errors when browser environments expose IDs as globals.

**Action:** Always prefer `<button type="button">` for interactive selection elements and ensure unique naming between JS variables and DOM IDs.
