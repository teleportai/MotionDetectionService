# GitHub platform governance (admin setup)

These settings are configured in the GitHub UI or via the GitHub API by organization/repo administrators. Nothing in this repository enforces them automatically.

## Repo access visibility and least privilege

1. Sign in to GitHub as an org owner or repo admin for `teleportai/MotionDetectionService`.
2. Open **Settings → General → Danger Zone** (or org **Settings → Member privileges**) and confirm repository visibility:
   - Use **Private** for production or sensitive data (motion detection, credentials, customer data).
   - Use **Internal** only if the org allows it and data is non-sensitive.
   - Avoid **Public** unless the repository is intentionally open source and contains no secrets.
3. Open **Settings → Collaborators and teams** (or org **Teams** with repo access):
   - Remove users and teams that no longer need access.
   - Prefer **team-based** grants over individual collaborators.
   - Grant the minimum role: **Read** for consumers, **Triage**/**Write** for contributors, **Maintain**/**Admin** only for platform owners.
4. Audit effective permissions (requires `gh` CLI or API token with `repo` / `read:org` scope):
   ```bash
   gh api repos/teleportai/MotionDetectionService/collaborators --paginate
   gh api repos/teleportai/MotionDetectionService/teams --paginate
   gh api repos/teleportai/MotionDetectionService --jq '{private, visibility, permissions}'
   ```
   Compare results to your data-classification policy; downgrade or revoke excess access.
5. Document the access model (who owns the repo, which teams have which roles) in `SECURITY.md` and keep `CODEOWNERS` aligned with review responsibility.

## Branch protection

1. Go to **Settings → Branches → Branch protection rules → Add rule**.
2. Branch name pattern: `master` (or your default branch).
3. Enable **Require a pull request before merging** (recommended: require approvals, dismiss stale reviews).
4. Enable **Require status checks to pass** (see next section).
5. Enable **Require branches to be up to date before merging** where appropriate.
6. Enable **Do not allow bypassing the above settings** for admins unless policy explicitly allows break-glass.

## Required status checks

1. Ensure CI/workflows publish check names (e.g. via GitHub Actions).
2. Under the same branch protection rule, enable **Require status checks to pass before merging**.
3. Select only checks that must gate merge (avoid stale or optional job names).
4. Save the rule and verify on a test PR that required checks block merge when failing.

## Ongoing review

- Re-run collaborator and team audits after org changes, offboarding, or visibility changes.
- Align repository visibility with the classification recorded in `SECURITY.md`.
