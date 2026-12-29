---
name: ts-webapp-workflow
description: >-
  Shared engineering, testing, linting, git-hook, and documentation workflow for
  client-first TypeScript/JavaScript web apps. Use when editing code, writing
  tests, or preparing commits in web app repositories.
---

# Client Web App Engineering Workflow

Apply these shared standards across client-first TypeScript/JavaScript web app repositories so per-repo `AGENTS.md` files stay focused strictly on project-specific invariants.

## Standard Command Contract

Rely on the shared npm script contract in every repo:

- `npm run check` — full pre-commit/pre-push verification (lint + typecheck + tests + build, adapted to the repo's stack).
- `npm run dev` — local development server.
- `npm run build` — production build.
- `npm test` — unit/integration test suite.

Before committing or pushing, run `npm run check` (plus any repo-specific E2E command listed in the local `AGENTS.md`) and confirm zero errors and zero warnings.

## Git Hook Discipline

- Repositories ship a zero-dependency `.githooks/pre-push` hook that runs `npm run check`, wired automatically via `"prepare": "git config core.hooksPath .githooks || true"`.
- Never bypass pre-push verification with `git push --no-verify`.

## Testing Discipline

- Prefer test-first updates for behavior changes and always add targeted regression tests for bug fixes, new features, or edge cases.
- Never skip tests, relax assertions, or disable ESLint/TypeScript rules to make checks pass — fix the underlying logic, type, or lint issue.
- Keep pure logic (game rules, algorithms, parsers, state transitions) decoupled from DOM/framework glue so it can be unit-tested cleanly.
- Use deterministic fuzz/invariant tests for stateful engines and `jsdom` (with an auto-boot guard) for DOM UI tests when applicable.

## Strict TypeScript & Minimal Dependencies

- In TypeScript repos, keep `strict: true` and avoid `any` or `@ts-ignore`.
- Prefer standard Web/Node APIs and minimal runtime dependencies; document rationale before introducing new runtime packages.
- Isolate `tsconfig` files per runtime environment (browser / edge worker / Node tests) where practical so server/Node APIs cannot leak into client bundles.

## Living Documentation & Git Hygiene

- Keep `README.md`, `AGENTS.md`, and relevant `docs/` files accurate in the same change whenever scripts, workflows, architecture, or invariants change.
- Never commit generated build artifacts (`dist/`, `public/app.js`, `public/app.js.map`), caches (`.wrangler/`, `node_modules/`), temp files, or secrets.
