## 2026-06-15 - Accessible Plan Selection and Visual Feedback

**Learning:** Interactive elements implemented as `div` tags are inaccessible to keyboard users and screen readers. Additionally, providing immediate visual feedback on focus (in addition to click) via Tailwind's `ring` utility significantly improves the clarity of selection for all users. Using a fallback for display text (e.g., `quota_limit || duration_limit`) ensures robust UI rendering across different data structures.

**Action:** Always use `<button type="button">` for selectable items. Implement unified selection management via a shared class (e.g., `.package-card`) and manage visual state by toggling `ring` classes on both `onclick` and `onfocus` events.
