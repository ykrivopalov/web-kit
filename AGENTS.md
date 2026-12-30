# AGENTS.md

`ykrivopalov/web-kit` is the **single canonical source of truth** for shared rules, agent skills, reusable GitHub Actions workflows, and starter templates across `ykrivopalov`'s client-first web apps.

## How Agents Should Use This Repo

- **Creating a new web app (zero extra prompting needed):** Read and follow [`.agents/skills/ts-webapp-bootstrap/SKILL.md`](./.agents/skills/ts-webapp-bootstrap/SKILL.md) end-to-end and copy/adapt the starter files in [`templates/`](./templates/). Do not ask the user to repeat engineering standards.
- **Working on an existing web app:** Follow [`.agents/skills/ts-webapp-workflow/SKILL.md`](./.agents/skills/ts-webapp-workflow/SKILL.md) for development, testing, linting, git hooks, and docs, and [`.agents/skills/webapp-preview-and-deploy/SKILL.md`](./.agents/skills/webapp-preview-and-deploy/SKILL.md) for publishing and `localhost.run` previews. Respect the target repository's own slim `AGENTS.md` for project-specific invariants.
- **Updating shared practices:** Edit files **only** inside this repository (`ykrivopalov/web-kit`). Never duplicate full rule or skill text into personal Antigravity skills or individual project `AGENTS.md` files.

## Core Always-On Rules

- **Single verification entry point:** Run `npm run check` (plus any repo-specific E2E command noted in the target repo's `AGENTS.md`) before committing or pushing.
- **Pre-push hooks:** Respect `.githooks/pre-push` wired via `"prepare": "git config core.hooksPath .githooks || true"`. Never pass `--no-verify`.
- **Test & lint integrity:** Add regression tests for bug fixes and new behavior. Never skip tests, relax assertions, or disable ESLint/TypeScript rules to pass checks.
- **Pure logic & strict types:** Decouple pure logic from UI/DOM glue. In TypeScript repos, keep `strict: true`, avoid `any` and `@ts-ignore`, and minimize runtime dependencies.
- **Living docs & clean git:** Update `README.md`, `AGENTS.md`, and relevant `docs/` in the same change. Never commit build outputs (`dist/`, `public/app.js`, `.wrangler/`, `node_modules/`).

## Repository Inventory

| Path | Purpose |
| --- | --- |
| `.agents/skills/ts-webapp-workflow/SKILL.md` | Shared coding, testing, linting, git-hook, and docs workflow |
| `.agents/skills/webapp-preview-and-deploy/SKILL.md` | Publish, CI verification, and `localhost.run` preview runbook |
| `.agents/skills/ts-webapp-bootstrap/SKILL.md` | Complete end-to-end blueprint for bootstrapping a new web app |
| `skills` → `.agents/skills` | Symlink for `npx skills add ykrivopalov/web-kit` & `agy plugin install` |
| `.github/workflows/ci-webapp.yml` | Reusable CI workflow (`npm ci`, `check-command`, optional `extra-command`) |
| `.github/workflows/deploy-cf-pages.yml` | Reusable Cloudflare Pages deploy workflow |
| `.github/workflows/deploy-gh-pages.yml` | Reusable GitHub Pages deploy workflow |
| `templates/` | Starter `.gitignore`, `package.json.example`, `.githooks/pre-push`, `tsconfig.base.json`, `eslint.config.mjs`, `index.html`, `manifest.webmanifest`, `public/_headers`, `AGENTS.md`, and ready-to-copy CI YAML files |
