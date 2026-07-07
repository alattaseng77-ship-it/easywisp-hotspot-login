## 2026-07-07 - Standardizing package selection and improving accessibility
**Learning:** In a dynamic UI where elements are rendered from JSON, standardizing the rendering logic into a single helper function prevents logic errors (like the broken loop found in `product_category_2`) and ensures consistent accessibility (ARIA labels, semantic buttons) and UX (focus states, selection feedback) across all categories.
**Action:** Always create a unified `render[Element]` function for dynamically generated interactive components to maintain a high bar for accessibility and visual consistency.
