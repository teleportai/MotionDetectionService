# MotionDetectionService

Motion detection service repository (`teleportai/MotionDetectionService`). Default branch: `master`.

## Platform governance and access

Team and repository permissions (collaborators, teams, private/internal/public visibility) are **host-level GitHub settings**, not represented in this clone.

- **Least-privilege access:** see [SECURITY.md](SECURITY.md).
- **Admin setup (branch protection, status checks, access audits):** see [docs/github-governance.md](docs/github-governance.md).
- **Review routing:** [.github/CODEOWNERS](.github/CODEOWNERS) — update team handles to match your org.

### Scope limitations (this environment)

| Capability | Status |
|------------|--------|
| Live collaborator / team list | Not in git; requires GitHub UI or API |
| `gh` CLI audits | Unavailable in readiness snapshot environments |
| Enforced branch protection / visibility | Configured on github.com only; docs describe steps, they are not enforced by files here |

Repository administrators should run the audit commands in `docs/github-governance.md` from a machine with `gh` authenticated to the `teleportai` org.
