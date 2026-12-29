# Shared Web App Agent Rules

These baseline rules apply to client-first TypeScript/JavaScript web apps using `web-kit`. Keep repository-level `AGENTS.md` files slim and focused only on project-specific invariants.

- **Single verification entry point:** Run `npm run check` (plus any repo-specific E2E command noted in the local `AGENTS.md`) before committing or pushing.
- **Pre-push hooks:** Respect `.githooks/pre-push` wired via `"prepare": "git config core.hooksPath .githooks || true"`. Never pass `--no-verify`.
- **Test & lint integrity:** Add regression tests for bug fixes and new behavior. Never skip tests, relax assertions, or disable ESLint/TypeScript rules to pass checks.
- **Pure logic & strict types:** Decouple pure logic from UI/DOM glue. In TypeScript repos, avoid `any` and `@ts-ignore` and keep runtime dependencies minimal.
- **Living docs & clean git:** Update `README.md`, `AGENTS.md`, and relevant `docs/` in the same change. Never commit build outputs (`dist/`, `public/app.js`, `.wrangler/`, `node_modules/`).
