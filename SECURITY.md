# Security policy

## Reporting vulnerabilities

Report security issues privately to the repository maintainers (do not open public issues for undisclosed vulnerabilities). Contact details should be provided by the `teleportai` organization security channel or maintainer list.

## Access model and least privilege

Repository access is managed on GitHub (org teams, collaborators, and repository visibility). This git snapshot cannot show who currently has access.

**Principles:**

- Grant access via **teams**, not long-lived individual admin grants where avoidable.
- Use **Read** or **Triage** for observers; **Write** for day-to-day contributors; reserve **Maintain** / **Admin** for owners who configure branch protection and secrets.
- Keep the repository **private** unless it is explicitly approved for public release and contains no credentials, customer data, or deployment secrets.
- Re-audit collaborators and teams after role changes or offboarding (see `docs/github-governance.md`).

**Data classification (align visibility to sensitivity):**

| Classification | Typical visibility | Notes |
|----------------|-------------------|--------|
| Internal / operational | Private | Default for motion-detection service code and configs |
| Restricted / credentials | Private, minimal admins | No secrets in git; use GitHub Environments / org secrets |
| Public / open source | Public only if approved | Requires security and legal review before changing visibility |

Administrators should verify live settings with GitHub **Settings → Collaborators and teams** and periodic API audits (`repos/{owner}/{repo}/collaborators`, `teams`).
