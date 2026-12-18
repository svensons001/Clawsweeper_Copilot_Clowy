# Work Log

## 2026-12-17 — Initial read-only host inspection

### Goal
Continue evaluating a ClawSweeper + GitHub Copilot + Clowy workflow, recording verified steps and keeping implementation gated on evidence and scope.

### Checks performed
- Connected to the intended host over SSH using the configured account and confirmed its identity.
- Searched likely home, service, and deployment locations for ClawSweeper files and Git working trees.
- Checked running processes, containers, and system/user service units for ClawSweeper-related matches.

### Results
- No ClawSweeper installation was found in the bounded paths and service checks.
- Other repositories and OpenClaw-related services were not modified.
- This was a bounded read-only check, not proof of absence from the entire host.

### Next steps
1. Select a low-risk pilot repository whose visibility and Copilot authorization support the chosen trigger.
2. Verify Copilot entitlement and the exact supported dispatch method.
3. Review least-privilege permissions, event filtering, duplicate suppression, audit logging, and human approval boundaries.

## 2026-12-18 — ClawSweeper receiver and two-bot runbook

### Verified work
- Started the existing local ClawSweeper Worker behind its existing Cloudflare Tunnel route.
- Kept webhook material outside Git and omitted all secret values from this log.
- Verified local/public health GETs, signed ping acceptance (HTTP 202), and a GitHub `installation.created` delivery (HTTP 202).
- Enabled the local Wrangler worker under user systemd with restart-on-failure and boot enablement.
- Added [docs/clowy-two-bot-workflow.md](docs/clowy-two-bot-workflow.md), covering app setup, least privilege, receiver operations, verification, Copilot delegation boundaries, and recovery.

### Limits / not done
- The worker runs in local Wrangler development mode; this is not a production Cloudflare deployment, and scheduled triggers do not run automatically in that mode.
- Copilot entitlement, repository authorization, and the full triage-to-PR flow remain unverified and are not enabled.
- No private hostnames, network addresses, key paths, secrets, or raw chat are included.

### Next steps
1. Select and authorize a compatible pilot repository.
2. Verify Copilot plan entitlement and supported dispatch path.
3. Review and test an explicit human-approved issue-to-PR flow before enabling automation.

## 2026-12-18 — Event-gated Copilot workflow investigation

### Verified work
- Confirmed the public pilot repository is reachable and its Copilot repository configuration reports automations enabled.
- Created the repository label `copilot-ready` as an explicit approval gate; the label alone has no behavior until an automation is attached.
- GitHub's Copilot automation documentation limits automations to private/internal repositories; the public pilot may therefore be ineligible. This is a plausible, not definitive, explanation for the 404 response.
- Proposed a shared Copilot automation triggered only when an issue is labeled `copilot-ready`, with event-actor write permission required, Copilot-trigger recursion disabled, and no merge/deployment/secret/permission changes in its task boundaries.
- Updated the operating procedure to require a bounded implementation, relevant tests, a linked PR, and human review/merge.

### Limits / not done
- Repository-scoped Copilot automation listing and creation both returned HTTP 404 `not found`. The response does not distinguish API-preview availability, entitlement, or authorization.
- No automation was created or enabled; the label currently starts no task. Copilot entitlement and end-to-end issue-to-PR behavior remain unverified.
- No test issue was created, no task was dispatched, and no secrets or private key material were written to the repository.

### Next steps
1. Use a private/internal pilot repository for Copilot Automations, or decide separately whether to change this repository's visibility.
2. Recheck Copilot entitlement and repo automation access for the eligible repo.
3. Configure the event-gated automation, then run a deliberately approved low-risk issue through task → PR → checks → human review before calling it operational.


## 2026-12-18 — PolyForm Noncommercial attribution

### Verified work
- Confirmed the repository has no existing LICENSE/COPYING file or README license claim; GitHub lists `svensons001` as its sole repository contributor.
- Added the official PolyForm Noncommercial License 1.0.0 text with the required notice `Copyright (c) 2026 Sven Hotzkow`.
- Updated README and runbook to identify the license and keep third-party material under its own terms.

### Limits
- This is a documentation-only repository; the license notice is scoped to the original material offered by this repository and does not establish rights over third-party materials.
- The change is in Draft PR #2 and is not merged.
