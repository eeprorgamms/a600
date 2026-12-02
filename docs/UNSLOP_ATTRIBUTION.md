# Unslop integration and attribution

Upstream: https://github.com/heydamir/unslop
Author: **Damir Sokolovsky** ([@heydamir](https://x.com/heydamir)).
Reviewed upstream tree: `620163eedb3529d9cd23a3994ed8d287d06f760d` (2026-12-02).
License: **Creative Commons Attribution 4.0 International (CC BY 4.0)**; license text copied to `.agents/skills/unslop/LICENSE`. Attribution is required for redistributed or adapted skill material.

## Installed in this repository

`.agents/skills/unslop/SKILL.md`, the six textual references under `references/`, and three optional scripts under `scripts/` are copied from upstream without content changes. Upstream binary reference images and examples were not vendored, so visual image links in the skill may need the original upstream repository. The scripts are not executed or wired into the project build. Snapshot/story workflows require their optional system dependencies and explicit review before use.

## Applying to customer websites

- Use as design-review guidance during UI polish, particularly to avoid generically AI-generated appearance.
- Audit typography, spacing, hierarchy, color, imagery, copy and motion; preserve the client's verified brand identity and user-approved layout.
- For A500, default to the skill's light-polish mode: do not radically redesign the existing site, fabricate images of services actually performed, or make changes to production merely by adding this skill.
- No extra runtime dependencies are introduced; Vite build should be unaffected.
- Review scripts and downstream usage before running. Never expose API keys, passwords or customer data to external tools.

This copies licensed **developer guidance**, not a component/library embedded in the public-facing website.
