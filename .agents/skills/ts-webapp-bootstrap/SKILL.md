---
name: ts-webapp-bootstrap
description: >-
  Complete end-to-end procedure for creating a brand-new client-first TypeScript
  web app (or aligning an existing repo) using ykrivopalov/web-kit standards,
  templates, pre-push hooks, PWA defaults, and reusable GitHub Actions workflows.
---

# New Web App Bootstrap Procedure

Follow this entire procedure automatically whenever the user asks to create a new web app (or align an existing repo) using `ykrivopalov/web-kit` — do not ask the user to repeat engineering standards.

## 1. Choose Default Stack (Unless User Specifies Otherwise)

- **Language & Build:** Strict TypeScript (`strict: true`, `noEmit: true`, `isolatedModules: true`, `erasableSyntaxOnly: true` for Node 22+ native TS) + **Vite** (or `esbuild` for tiny zero-framework apps).
- **UI & Dependencies:** Prefer zero unnecessary runtime dependencies and vanilla TS/DOM for simple tools and games; add React only when rich multi-component stateful UI warrants it.
- **Tests:** Built-in `node --test --experimental-test-coverage` for Node 22+ pure logic and unit tests (or Vitest + `jsdom` when testing complex DOM interactions).
- **Hosting & CI:**
  - Pure static client app → **GitHub Pages** (`templates/ci-gh-pages.yml`).
  - Client app needing edge API functions or Cloudflare Workers/Pages → **Cloudflare Pages** (`templates/ci-cf-pages.yml`).
  - Library or CI-only repo → **CI only** (`templates/ci-only.yml`).

## 2. Create / Initialize Repository

- In an Antigravity project with GitHub connected, create the repo with `create_github_repository` (default to `private: false` only if GitHub Pages on Free plan or public sharing is desired; ask only if visibility is ambiguous and matters for hosting).
- Otherwise initialize locally with `git init -b main`.

## 3. Copy & Adapt Starter Files from `templates/`

Copy the templates directly from this repository's `templates/` directory (replacing `<project-name>` and placeholders):

1. **`templates/.gitignore`** → `.gitignore`
2. **`templates/package.json.example`** → `package.json` (ensure scripts contract: `prepare`, `dev`, `build`, `lint`, `typecheck`, `test`, `test:coverage`, `check`).
3. **`templates/.githooks/pre-push`** → `.githooks/pre-push` (keep executable mode `0755`).
4. **`templates/tsconfig.base.json`** → `tsconfig.base.json`, plus runtime-isolated tsconfigs (e.g., `tsconfig.json` for app/DOM with `types: []`, `tsconfig.tests.json` for Node tests with `types: ["node"]`, and `tsconfig.functions.json` if edge functions exist).
5. **`templates/eslint.config.mjs`** → `eslint.config.mjs` (ESLint 9 flat config + `typescript-eslint`, scoping browser/worker/Node globals).
6. **`templates/index.html`** → `index.html` (responsive viewport, PWA meta tags, `./manifest.webmanifest`, `./icon.svg`).
7. **`templates/manifest.webmanifest`** → `public/manifest.webmanifest` (plus create a clean vector `public/icon.svg` matching the app).
8. **`templates/public/_headers`** → `public/_headers` (`Cache-Control: no-cache` on `/` and `/index.html`).
9. **CI/CD workflow** → `.github/workflows/ci.yml` copied from one of:
   - `templates/ci-gh-pages.yml`
   - `templates/ci-cf-pages.yml`
   - `templates/ci-only.yml`
10. **`templates/AGENTS.md`** → `AGENTS.md` (keep slim: 15–30 lines with only project-specific invariants, docs links, and any extra E2E command beyond `npm run check`).
11. **`README.md`** → concise overview, features, structure, local dev, `npm run check`, and deploy target.

## 4. Install Dependencies & Verify End-to-End

1. Install dev dependencies (e.g. `typescript`, `eslint`, `@eslint/js`, `globals`, `typescript-eslint`, `@types/node`, and `vite` or `esbuild`).
2. Run `npm run prepare` (automatically wires `.githooks/pre-push` via `core.hooksPath`).
3. Implement minimal clean app code decoupled into pure testable logic + thin UI layer, with unit tests covering the pure logic.
4. Run `npm run check` and confirm zero lint errors, zero type errors, passing tests with strong coverage, and a clean production build (`dist/` not committed).
5. Check `git status`, commit to `main`, and push (`git push -u origin main`), confirming the pre-push hook passes.
6. Verify the triggered GitHub Actions workflow completes with `success`:
   ```bash
   gh run list --limit 5
   gh run watch <run-id> --exit-status
   ```
