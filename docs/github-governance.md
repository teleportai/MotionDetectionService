# GitHub platform governance (admin actions)

Repository files **do not** enforce branch protection, required status checks, or repository visibility. Only GitHub organization or repository administrators can apply these settings via the GitHub UI or authenticated API/`gh` CLI.

Use [`.env.example`](../.env.example) for `GITHUB_REPOSITORY` and `GITHUB_HOST`. Authenticate before any verification:

```bash
gh auth login
export GITHUB_REPOSITORY=teleportai/MotionDetectionService
```

Replace placeholder check names below with your team’s required CI jobs (see `docs/ai-readiness-decisions.md` when present).

---

## G1 — Branch protection

**Goal:** Prevent direct pushes and require review on the default branch (`master`).

### GitHub UI

1. Open **Settings → Branches** for `teleportai/MotionDetectionService`.
2. **Add branch protection rule** for `master` (or pattern matching your default branch).
3. Enable as appropriate for your policy:
   - **Require a pull request before merging** (approvals ≥ 1).
   - **Require status checks to pass before merging** (configure checks in G2).
   - **Require branches to be up to date before merging**.
   - **Do not allow bypassing the above settings** (except documented break-glass roles).
   - **Restrict who can push** (optional; often no direct pushes to `master`).

### `gh` CLI (verify or audit)

```bash
gh api repos/teleportai/MotionDetectionService/branches/master/protection
```

To configure via API, use [GitHub branch protection endpoints](https://docs.github.com/en/rest/branches/branch-protection); org policy may restrict repository-level changes.

---

## G2 — Required status checks

**Goal:** Named CI checks must pass before merge on protected branches.

### GitHub UI

1. **Settings → Branches →** edit the rule for `master`.
2. Under **Require status checks to pass before merging**, search and select each required job, for example:
   - `build`
   - `test`
   - `lint`  
   (Use exact names as reported by your CI provider on pull requests.)
3. Save the rule. Checks appear only after they have run at least once on a PR.

### `gh` CLI (inspect)

```bash
gh api repos/teleportai/MotionDetectionService/branches/master/protection \
  --jq '.required_status_checks'
```

---

## G3 — Repository visibility and access

**Goal:** Visibility matches policy (e.g. private for internal services); access is auditable.

### GitHub UI

1. **Settings → General → Danger Zone** (visibility) — confirm **Private**, **Internal**, or **Public** per org policy.
2. **Settings → Collaborators and teams** — review who has admin, maintain, write, and read access.
3. At the **organization** level, confirm team membership and base permissions do not over-grant access.

### `gh` CLI (inspect)

```bash
gh repo view teleportai/MotionDetectionService --json visibility,isPrivate
gh api repos/teleportai/MotionDetectionService/collaborators
```

---

## Verification checklist (post-admin)

After settings are applied:

- [ ] `gh api repos/teleportai/MotionDetectionService/branches/master/protection` returns protection rules.
- [ ] Required status check names match live CI job names on a test PR.
- [ ] Visibility and collaborator list match security policy.
- [ ] Re-run the platform-governance readiness scan with `gh` available and `GITHUB_REPOSITORY` set.

---

## Evidence limits in automated scans

When the scanner environment lacks `gh` or a populated `.env`, **G1–G3 evidence is blocked** — only this runbook and [AGENTS.md](../AGENTS.md) apply. That is expected; do not mark in-repo markdown as proof of enforcement.
