## 2026-06-21 - Accessible Package Selection and Visual Feedback

**Learning:** Selectable items like data packages should be implemented using semantic `<button type="button">` elements rather than generic `<div>`s to ensure keyboard accessibility. Visual selection states can be effectively communicated using high-contrast borders or rings (e.g., Tailwind's `ring-white ring-4`) while maintaining the design's aesthetic. Complex visual content inside these buttons should be hidden from screen readers using `aria-hidden="true"`, with a descriptive `aria-label` provided on the button itself.

**Action:** Always prefer semantic buttons for interactive selection components and ensure every interactive element has a persistent visual feedback state (like a ring or border) when selected or focused.
