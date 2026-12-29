---
name: ts-webapp-bootstrap
description: >-
  Blueprint and checklist for bootstrapping new client-side TypeScript web apps
  or aligning existing web repos with ykrivopalov/web-kit standards (CI,
  pre-push hooks, ESLint, tsconfig, PWA, caching headers, slim AGENTS.md).
---

# TypeScript Web App Bootstrap Checklist

Use `ykrivopalov/web-kit` as the shared baseline when creating a new web app or unifying an existing one.

## Shared Workflows (`ykrivopalov/web-kit`)

Call the reusable GitHub Actions workflows from `.github/workflows/`:

- `ykrivopalov/web-kit/.github/workflows/ci-webapp.yml@main` — runs `npm ci`, `check-command` (default `npm run check`), and optional `extra-command` (e.g. E2E tests).
- `ykrivopalov/web-kit/.github/workflows/deploy-cf-pages.yml@main` — builds and deploys to Cloudflare Pages (requires `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets).
- `ykrivopalov/web-kit/.github/workflows/deploy-gh-pages.yml@main` — builds and publishes to a GitHub Pages branch (`gh-pages`).

Starter configs live under `templates/` in `ykrivopalov/web-kit`.

## Repository Baseline Checklist

1. **Unified `package.json` scripts:**
   - `"prepare": "git config core.hooksPath .githooks || true"`
   - `"check"`: runs lint + typecheck (if TS) + tests (with coverage where supported) + build
   - `"dev"`, `"build"`, `"lint"`, `"typecheck"` (if TS), `"test"`
2. **Pre-push hook:** `.githooks/pre-push` (mode `0755`) invoking `npm run check`.
3. **TypeScript isolation:** split `tsconfig` per runtime (`browser`, `worker`/`functions`, `tests`) extending `tsconfig.base.json` (`strict: true`, `noEmit: true`, `isolatedModules: true`; add `erasableSyntaxOnly: true` for Node 22+ native TS).
4. **ESLint 9 flat config:** `eslint.config.mjs` with `@eslint/js`, `globals`, and `typescript-eslint`, scoping browser/worker/Node globals cleanly.
5. **PWA baseline:** `manifest.webmanifest`, clean app icon(s), `<link rel="manifest">`, `theme-color`, and mobile web-app meta tags.
6. **Cache headers & busting:** `_headers` setting `Cache-Control: no-cache` for `/` and `/index.html`, plus automatic content-hash bundling (Vite) or build-time `?v=<hash>` stamping.
7. **Slim `AGENTS.md` (15–30 lines):** keep only project-specific invariants, links to `README.md` / `docs/`, and extra commands beyond `npm run check`.
