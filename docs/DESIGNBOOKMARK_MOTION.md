# DesignBookmark Motion — UI animation reference

Resource: https://designbookmark.com/motion
Reviewed: 2026-12-02.

## What it provides

DesignBookmark Motion is a public, browsable catalog of animated interface examples, with live demonstrations and prompts intended for Claude/Codex. Listed categories include buttons, inputs, navigation, cards, AI and text. It is an **inspiration and prompt resource**, not a dependency installed in this app.

Relevant examples:
- https://designbookmark.com/motion/roll-links — subtle navigation-link treatment
- https://designbookmark.com/motion/spring-dropdown — possible interaction inspiration for dropdowns (verify design and keyboard behavior)
- https://designbookmark.com/motion/focus-mode — focus/attention transitions, not needed for this carwash site

## How to apply to our business sites

1. Start from the business outcome: make services and the call-to-action easier to find and use. Do not animate for decoration alone.
2. Select at most 1–2 restrained interactions per page. For A500, consider a 120–180 ms hover/focus response on buttons or a menu open/close transition. Do not add a motion dependency when CSS transitions suffice.
3. Rebuild the interaction natively with existing React/CSS and review the prompt for accuracy; never paste code into production without verification.
4. Honor `prefers-reduced-motion`; ensure keyboard interaction and visible focus are not replaced by hover-only effects. Animations must not block taps, navigation or page load.
5. Favor `transform` and `opacity` for smooth animations; avoid expensive scrolling effects, layout thrashing, autoplay loops or excessive spring bounce.
6. Verify 320px and 390px mobile widths, desktop, page speed, touch behavior and reduced-motion behavior before any release.
7. For third-party snippets, verify original authorship, applicable license and attribution before directly copying source code. The site's marketing claim that components are free does not independently establish a license for wholesale copying.

## Integration status

Added as an AI-development design reference. No library, generated snippets or runtime scripts have been added to the A500 website. Existing customer-approved visuals and live deployment remain unchanged.

Companion guidance: [Unslop](UNSLOP_ATTRIBUTION.md) for visual consistency; [Deft](DEFT_REFERENCE.md) for optional agent skills.
