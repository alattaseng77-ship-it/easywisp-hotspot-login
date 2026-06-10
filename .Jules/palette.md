## 2025-05-14 - [Captive Portal Accessibility and Feedback]
**Learning:** Hotspot captive portals frequently use `div` elements with `onclick` handlers for package selection, which are not keyboard-accessible. Additionally, they often lack visual focus/selection indicators, leaving users unsure if their tap was registered.
**Action:** Replace interactive `div` containers with `<button type="button">` and implement a selection class (e.g., Tailwind `ring-4`) to provide instant visual confirmation of user choice.
