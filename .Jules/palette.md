## 2026-06-12 - [Improved accessibility and feedback for plan selection]
**Learning:** In static Mikrotik templates using Tailwind/jQuery, using `button` elements instead of `div` for selection provides native keyboard accessibility. Visual feedback using `ring` classes is highly effective for touch and keyboard users.
**Action:** Always prefer semantic buttons for interactive selection lists and ensure `onfocus` triggers the same visual feedback as `onclick`. Use `sr-only` spans for descriptive labels when visual text is fragmented.
