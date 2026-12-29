# web-kit

Shared reusable GitHub Actions workflows, starter templates, and an Antigravity agent plugin for client-first TypeScript/JavaScript web apps.

## Reusable GitHub Actions Workflows

### 1. CI (`ci-webapp.yml`)

Runs `npm ci`, `check-command` (default `npm run check`), and optional `extra-command`.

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

Builds and deploys a static directory (plus optional Pages Functions) to Cloudflare Pages. Requires `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets.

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

Builds and publishes a directory to `gh-pages`.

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

## Starter Templates (`templates/`)

Copy the files you need when bootstrapping a new repository:

- `templates/.githooks/pre-push` — zero-dependency hook calling `npm run check` (wire with `"prepare": "git config core.hooksPath .githooks || true"`).
- `templates/tsconfig.base.json` — strict ES2022 config with `erasableSyntaxOnly: true` for Node 22+ native TS.
- `templates/eslint.config.mjs` — ESLint 9 flat config with `typescript-eslint`.
- `templates/public/_headers` — `Cache-Control: no-cache` for `/` and `/index.html`.
- `templates/manifest.webmanifest` — minimal standalone PWA manifest.
- `templates/AGENTS.md` — slim project-specific instructions template.

## Antigravity Plugin (`plugin/web-agent-kit/`)

Packages the shared rules (`rules/AGENTS.md`) and skills (`ts-webapp-workflow`, `webapp-preview-and-deploy`, `ts-webapp-bootstrap`). For local setups, register `plugin/web-agent-kit` in `~/.gemini/config/plugins.json`.
