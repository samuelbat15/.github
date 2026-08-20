# gstack/.github

## Deploy Configuration (configured by /setup-deploy)

- Platform: GitHub Actions (container image publish, not a web app)
- Production artifact: `ghcr.io/{github.repository}/ci:latest` — rebuilt from
  `docker/Dockerfile.ci` on every push to `main` that touches
  `docker/Dockerfile.ci` or `package.json`, weekly on Monday 06:00 UTC, or via
  manual `workflow_dispatch`. `{github.repository}` resolves at CI time to
  whichever GitHub repo this `.github/` directory is actually pushed under —
  no git remote is configured locally yet, so the exact `ghcr.io/...` path
  can't be pinned here. Set it once a remote exists.
- Deploy workflow: `workflows/ci-image.yml`
- Deploy status command: `gh run list --workflow ci-image.yml --branch main --limit 1`
- Merge method: squash (repo convention, not yet enforced here)
- Project type: CI/workflow infra repo (no web server, no traditional URL)
- Post-deploy health check: `gh run list --workflow ci-image.yml --branch main --status completed --limit 1`
  — confirms the last image rebuild on main succeeded

### Custom deploy hooks

- Pre-merge: none configured
- Deploy trigger: automatic on push to `main` (path-filtered, see above)
- Deploy status: `gh run list --workflow ci-image.yml --branch main --limit 1`
- Health check: `gh run list --workflow ci-image.yml --branch main --status completed --limit 1`
