# UI SDK — accessible interaction toolkit

Official website: https://ui-sdk.dev/
Docs: https://ui-sdk.dev/docs
React installation: https://ui-sdk.dev/docs/react/installation
Component reference: https://ui-sdk.dev/docs/react/components
Reviewed: 2026-12-02.

## What it is

UI SDK provides headless, composable interface behaviors in TypeScript for focus management, keyboard navigation, selection, popups, typeahead, drag and drop, and accessible ARIA patterns. Its adapters work with React and other frameworks. It is not a generic website template or a visual-effects collection.

The official React quickstart requires **React 19+** and packages `@ui-sdk/react` and `@ui-sdk/core`. UI SDK is currently **beta**; consult current documentation for changes before integration.

## Compatibility with our projects

- The existing A500 demo runs React 18, React Router and Vite. **Do not install UI SDK into A500** merely to use this resource; a React major-version migration needs a separate compatibility review and regression tests.
- Consider UI SDK for new React 19+ projects when complex interactions warrant it (accessible combobox, date picker, menu, tabs, dialogs).
- Prefer native HTML and existing components for simple buttons, anchors, forms and site navigation. Avoid dependencies without a specific benefit.
- For a new implementation, first consult the official installation docs and local package documentation. The UI SDK setup guide specifically directs agents to read `node_modules/@ui-sdk/react/docs/llms.txt`, and the relevant sections of `core.md` and `rendering.md`.
- Test keyboard navigation (Tab, arrow keys and Escape), focus restoration, screen-reader labels, mobile/touch, performance and `prefers-reduced-motion`.
- As with any dependency, review the **exact package version and its license** before copying code or shipping to commercial customers.

## Status

Registered as a development resource and linked in AGENTS.md. Not installed as a runtime dependency. No changes were made to A500 source files, deployed site, or build configuration.

## Companion resources

- Deft: [DEFT_REFERENCE.md](DEFT_REFERENCE.md) — agent skills discovery.
- Unslop: [UNSLOP_ATTRIBUTION.md](UNSLOP_ATTRIBUTION.md) — visual cleanup and consistency.
- DesignBookmark Motion: [DESIGNBOOKMARK_MOTION.md](DESIGNBOOKMARK_MOTION.md) — interaction inspiration.
