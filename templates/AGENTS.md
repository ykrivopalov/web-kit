# AGENTS.md

Project-specific instructions for `<project-name>`. Shared engineering, testing, git-hook, and deploy rules live in [`ykrivopalov/web-kit`](https://github.com/ykrivopalov/web-kit) (`.agents/skills/ts-webapp-workflow`, `webapp-preview-and-deploy`, `ts-webapp-bootstrap`).

## Verification

- `npm run check` — lint, typecheck, tests, and production build.
- `<extra-command>` — optional E2E or smoke test command.

## Architecture & Invariants

1. **<Invariant 1>:** ...
2. **<Invariant 2>:** ...
3. **<Invariant 3>:** ...

## Deployment & Docs

- Deploy target: `<Cloudflare Workers / Cloudflare Pages / GitHub Pages>`.
- Keep [`README.md`](./README.md) and any files under `docs/` updated in the same change.
