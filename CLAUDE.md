# gstack/.github

## Deploy Configuration (configured by /setup-deploy)

- Platform: GitHub Actions (container image publish, not a web app)
- Production artifact: `ghcr.io/{github.repository}/ci:latest` — rebuilt from
  `.github/docker/Dockerfile.ci` on every push to `main` that touches
  `.github/docker/Dockerfile.ci` or `package.json`, weekly on Monday 06:00 UTC,
  or via manual `workflow_dispatch`. `{github.repository}` resolves to
  `samuelbat15/.github`, the repo this directory is pushed to as origin.
- Repo structure note: this repo IS the `.github/` directory content (its own
  standalone GitHub repo, remote `samuelbat15/.github`), so any file GitHub or
  a tool expects under a `.github/` prefix (workflows, actionlint config,
  dependabot config, CODEOWNERS) must have that literal `.github/` prefix
  *inside this repo* — e.g. `.github/workflows/*.yml`, not `workflows/*.yml`.
  Files without that convention (`.gitleaks.toml`, `VERSION`, etc. when
  present) stay at repo root as usual.
- Deploy workflow: `.github/workflows/ci-image.yml`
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
