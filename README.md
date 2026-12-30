# web-kit

Single canonical source of truth for shared agent rules, skills, reusable GitHub Actions workflows, and starter templates for client-first TypeScript/JavaScript web apps.

## Zero-Duplication Layout

- [`AGENTS.md`](./AGENTS.md) — entry point loaded automatically when `web-kit` is attached to an Antigravity project (or referenced by name).
- [`.agents/skills/`](./.agents/skills/) — canonical shared skills (auto-discovered by Antigravity Remote Agents, Antigravity IDE/CLI, Codex, and Cursor):
  - `ts-webapp-workflow` — shared engineering, testing, linting, git-hook, and docs workflow.
  - `webapp-preview-and-deploy` — publish, CI verification, and `localhost.run` preview runbook.
  - `ts-webapp-bootstrap` — complete end-to-end procedure for creating a new web app without extra prompting.
- `skills` → `.agents/skills` — relative symlink enabling `npx skills add ykrivopalov/web-kit` and `agy plugin install https://github.com/ykrivopalov/web-kit` with zero file duplication.
- [`plugin.json`](./plugin.json) — root plugin manifest for direct installation from GitHub.
- [`.github/workflows/`](./.github/workflows/) — reusable GitHub Actions workflows (`ci-webapp.yml`, `deploy-cf-pages.yml`, `deploy-gh-pages.yml`).
- [`templates/`](./templates/) — starter `.gitignore`, `package.json.example`, `.githooks/pre-push`, `tsconfig.base.json`, `eslint.config.mjs`, `index.html`, `manifest.webmanifest`, `public/_headers`, `AGENTS.md`, and ready-to-copy CI YAML templates (`ci-only.yml`, `ci-cf-pages.yml`, `ci-gh-pages.yml`).

## Reusable GitHub Actions Workflows

### 1. CI (`ci-webapp.yml`)

```yaml
jobs:
  ci:
    uses: ykrivopalov/web-kit/.github/workflows/ci-webapp.yml@main
    with:
      node-version: '22'
      submodules: 'false'
      check-command: npm run check
      extra-command: ''
```

### 2. Deploy to Cloudflare Pages (`deploy-cf-pages.yml`)

Requires `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets.

```yaml
jobs:
  deploy:
    needs: ci
    permissions:
      contents: read
      deployments: write
    uses: ykrivopalov/web-kit/.github/workflows/deploy-cf-pages.yml@main
    with:
      project-name: my-project
      dist-dir: dist
      branch: main
      node-version: '22'
      submodules: 'false'
      build-command: npm run build
      create-project: true
    secrets: inherit
```

### 3. Deploy to GitHub Pages (`deploy-gh-pages.yml`)

```yaml
jobs:
  deploy:
    needs: ci
    permissions:
      contents: write
    uses: ykrivopalov/web-kit/.github/workflows/deploy-gh-pages.yml@main
    with:
      dist-dir: dist
      publish-branch: gh-pages
      node-version: '22'
      build-command: npm run build
```

## Using with Agents

- **Antigravity Remote Agents (live auto-sync):**
  - Attach `ykrivopalov/web-kit` as a repository resource in a project — Antigravity automatically discovers `AGENTS.md` and `.agents/skills/*` on every session from fresh `main`.
  - Even without attaching `web-kit`, a single thin `web-kit` loader skill fetches the latest `AGENTS.md`, `.agents/skills/*/SKILL.md`, and `templates/` directly from GitHub.
- **Local CLI / Cross-tool agents:**
  - `agy plugin install https://github.com/ykrivopalov/web-kit`
  - `npx skills add ykrivopalov/web-kit -g`
