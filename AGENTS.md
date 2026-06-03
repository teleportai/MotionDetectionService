# Agent guidance

## Evidence limits (platform governance)

This repository documents platform governance expectations in-repo, but **cannot supply live GitHub evidence** in the readiness scan/fix environment.

| Limitation | Impact |
|------------|--------|
| **`gh` CLI unavailable** | Criteria **G1** (branch protection), **G2** (required status checks — platform facet), and **G3** (repository visibility) cannot be read or changed from this workspace. Remediation is **industry-only**: documented admin steps in [docs/github-governance.md](docs/github-governance.md). |
| **No committed `.env`** | Org/repo host coordinates are provided via [`.env.example`](.env.example) (`GITHUB_REPOSITORY`, `GITHUB_HOST`). Copy to `.env` locally; never commit secrets. |
| **Settings not enforceable in Git** | No file in this tree applies branch protection, required checks, or visibility. Do not treat markdown or config here as proof that GitHub settings are active. |

### What humans must do to close the evidence gap

1. Install and authenticate the GitHub CLI: `gh auth login`.
2. Export coordinates (or use `.env` from `.env.example`):
   - `export GITHUB_REPOSITORY=teleportai/MotionDetectionService`
3. Apply org/repo settings per [docs/github-governance.md](docs/github-governance.md).
4. Re-run the platform-governance scan against the live repository.

### Out of scope for this criterion

- **G4 (Sonar)**: Requires `docs/ai-readiness-decisions.md` and `sonar-project.properties` — not part of “Evidence limits declared.”
- **G6 (MCP)**: MCP server configuration is documented separately when that criterion is queued.
