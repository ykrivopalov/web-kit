---
name: webapp-preview-and-deploy
description: >-
  Preview and deployment workflow for web apps hosted on Cloudflare Workers,
  Cloudflare Pages, and GitHub Pages. Use when publishing changes, verifying
  CI/CD deploys, or setting up a temporary remote preview link.
---

# Web App Preview and Deployment Workflow

## Default Publish Flow

1. Run `npm run check` (and any repo-specific E2E suite noted in the local `AGENTS.md`) and verify everything passes.
2. Check `git status` to ensure no generated artifacts or unintended files are staged.
3. Commit and push to `main` to trigger automated CI and deployment (GitHub Actions / Cloudflare Git integration) — **unless** the user explicitly asks to preview first or keep changes local.

## Post-Push CI/Deploy Verification

When GitHub Actions handles CI or deployment:

```bash
gh run list --limit 5
gh run watch <run-id> --exit-status
```

Inspect logs with `gh run view <run-id> --log-failed` if a run fails, fix the root cause, re-verify locally, and push again.

## Remote Preview Without Deploying

When the user wants a mobile/remote browser preview before deploying:

1. Build and start the local dev server as a background daemon (`IsDaemon: true`) on its configured port (e.g., `8080`, `5173`, or `8787`).
2. Start a temporary tunnel as a background daemon (`IsDaemon: true`):
   ```bash
   ssh -o StrictHostKeyChecking=accept-new -o ServerAliveInterval=30 -R 80:localhost:<PORT> nokey@localhost.run
   ```
3. Verify the generated `https://*.lhr.life` URL responds with `HTTP 200` and share it immediately.
4. Terminate the tunnel daemon once testing or deployment is finished.
