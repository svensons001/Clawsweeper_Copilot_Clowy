# ClawSweeper + Copilot + Clowy (OpenClaw)

This public project log explores a safe workflow connecting ClawSweeper, GitHub Copilot, and Clowy running in OpenClaw.

**Runbook:** [Clowy two-bot installation and operating workflow](docs/clowy-two-bot-workflow.md)

## Current status (2026-12-18)

### Objective
Detect repository errors, let Clowy triage evidence-backed findings, and route eligible, explicitly approved coding work to GitHub Copilot. Keep human review and merge control.

### Completed
- Documented the intended flow: CI/error evidence → bounded Clowy triage → approved Copilot task → proposed pull request → human review/merge.
- Reviewed ClawSweeper orchestration: it currently uses Codex for read-only review; deterministic project code controls authorization and apply operations. Copilot is not a native ClawSweeper review/coding engine.
- Verified a local ClawSweeper webhook receiver behind a Cloudflare Tunnel. Local/public health checks, a signed ping, and a GitHub `installation.created` delivery returned successful responses (HTTP 202).
- Enabled the local worker as a user systemd service with loopback binding, restart-on-failure, and boot enablement.
- Added a credential-free runbook covering GitHub App setup, least privilege, tunnel/worker operation, verification, triage, Copilot delegation boundaries, and recovery.
- Added `copilot-ready` as the maintainer approval gate for the GitHub Actions dispatch.
- Implemented the public-repository dispatch in [PR #3](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/3), now merged. The workflow validates human approval, issue state and assignment history.
- Configured a repository-scoped Actions secret and verified live Copilot assignment on [issue #4](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/issues/4). Copilot opened [PR #5](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/5), containing the requested documentation change.
- Fixed recognition of GitHub's returned Copilot bot identity in [PR #6](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/6), now merged.
- Successful assignment confirms Copilot access for this repository and the configured user token at test time.

### Not implemented / unverified
- This repository is public; GitHub documents Copilot Automations as available only for private/internal repositories, so the pilot may be ineligible. Repo-scoped automation list/create calls returned HTTP 404; no automation was created.
- The initial Actions job reported failure despite successful assignment and PR creation. The correction is merged; a live follow-up test of the corrected workflow is pending.
- Clowy reported unsuccessful attempts to save the scheduled monitoring job: invalid slot association, then a tool invocation syntax error. Monitoring is not confirmed active.
- The local Wrangler worker is not a production Cloudflare deployment; local scheduled triggers do not run automatically.

## Operating principles
- Report verified observations separately from proposals.
- Never commit credentials, private keys, tokens, private source, or raw conversation data.
- Keep repository scope least-privilege; do not install an App on all repositories by default.
- Never claim automation is live until a real end-to-end test has verified it.
- Preserve human approval, review, and merge control.

## License and attribution

The original workflow and documentation in this repository are offered under the [PolyForm Noncommercial License 1.0.0](LICENSE).

Required Notice: Copyright (c) 2026 Sven Hotzkow.

Third-party material remains under its own applicable terms. The license does not revoke permissions previously granted for earlier distributions.
