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

## 2026-12-18 — GitHub Actions dispatch and Copilot smoke test

### Verified work
- Installed Wrangler 4.176.0 on the host. A temporary Worker dry-run build passed. Installed the ClawSweeper checkout's pinned pnpm 12.15.0 via Corepack and restored the locked dependencies, including pako 3.0.2. The ClawSweeper dashboard Worker dry-run build passed.
- Implemented the public-repository dispatch workflow in [PR #3](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/3), now merged. It checks the human approver's repository permission, live issue state/label, and current/historical Copilot assignments. Ten simulated API cases passed.
- Verified that the first [Actions run](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/actions/runs/50220870935) failed explicitly because the required Actions secret was missing.
- The owner created a 30-day, repository-scoped GitHub user token and stored it in the repository's `COPILOT_DISPATCH_TOKEN` Actions secret. Its presence was verified without reading the token value.
- Re-ran the failed job for the approved [test issue #4](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/issues/4). GitHub assigned Copilot, and Copilot produced [PR #5](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/5), linked to the issue. Verified that the PR changes only README.md, matching the test task. It is still open as a draft.
- The assignment job incorrectly reported failure because GitHub returned the bot as `login: Copilot`, `type: Bot`, whereas the assignment request uses `copilot-swe-agent[bot]`. [PR #6](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/6) fixes response and duplicate-detection matching for both identities. Six additional simulated cases passed; PR #6 is now merged.

### Clowy follow-up (reported by the operator)
- Clowy inspected PR #5 and #6 and attempted to save a monitoring automation before starting the next harmless test.
- The first attempt created a plan without a valid slot assignment; OpenClaw rejected the job association. The second attempt used the returned slot ID but its invocation code contained a syntax error.
- Clowy reported no active monitoring job. Its report is not an independently verified OpenClaw runtime trace. No successful retry has been established.

### Next steps
1. Repair or reuse the existing Clowy automation plan, associate the job using the returned valid slot ID, and confirm the stored job is active before claiming monitoring is running.
2. With PR #6 merged, run one explicitly approved low-risk follow-up issue. Verify the corrected Actions run succeeds, Copilot is assigned exactly once, and the linked PR matches the approved scope.
3. Review the test PRs and retain human merge control. The original issue-to-PR delegation is verified; the patched workflow's live result and Clowy's scheduled monitoring remain outstanding.
