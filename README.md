# ClawSweeper + Copilot + Clowy (OpenClaw)

This public project log explores a safe workflow connecting ClawSweeper, GitHub Copilot, and Clowy running in OpenClaw.

**Runbook:** [Clowy two-bot installation and operating workflow](docs/clowy-two-bot-workflow.md)

## Current status (2026-12-18)

### Objective
Detect repository errors, let Clowy triage evidence-backed findings, and route eligible, explicitly approved coding work to GitHub Copilot. Keep human review and merge control.

### Components and agent roles
- **ClawSweeper (local/offline service):** the self-hosted review and maintenance bot. Its deterministic workflows ingest GitHub events and scheduled candidates, maintain review records, and enforce policy gates. Model-backed review is proposal-only; applying a close/comment is a separate guarded lane. It is not the same thing as GitHub Copilot.
- **Clowy (OpenClaw):** the coordinating assistant. Clowy examines evidence, triages a finding, explains options, and routes only a human-approved, bounded coding task. Clowy does not replace ClawSweeper's policy engine or independently authorize merges.
- **GitHub Copilot coding agent:** the optional implementation worker for an explicitly approved issue. Copilot works in its own branch/PR; its PR is separate from any dispatch receipt and requires human review.
- **Human maintainer:** owns approval, scope, review, and merge decisions.

The local ClawSweeper service's webhook receiver is separate from its review engine and from the proposed GitHub Actions dispatch. A successful signed webhook ping proves the receiver accepts a request; it does not prove that Copilot was dispatched or produced a correct implementation.

### Completed
- Documented the intended flow: CI/error evidence → bounded Clowy triage → approved Copilot task → proposed pull request → human review/merge.
- Reviewed ClawSweeper orchestration: it currently uses Codex for read-only review; deterministic project code controls authorization and apply operations. Copilot is not a native ClawSweeper review/coding engine.
- Verified a local ClawSweeper webhook receiver behind a Cloudflare Tunnel. Local/public health checks, a signed ping, and a GitHub `installation.created` delivery returned successful responses (HTTP 202).
- Enabled the local worker as a user systemd service with loopback binding, restart-on-failure, and boot enablement.
- Added a credential-free runbook covering GitHub App setup, least privilege, tunnel/worker operation, verification, triage, Copilot delegation boundaries, and recovery.
- Added the repository label `copilot-ready` as a proposed human-approval gate; it does not launch Copilot by itself.
- Added a proposed GitHub Actions dispatch workflow for public repositories. It assigns an approved issue to Copilot through the issues API after checking the label, the approver's repository permission and assignment history.
- Smoke-tested the dispatch/report path with issue #9: Copilot assignment was confirmed, receipt PR #11 was generated and merged, Copilot's no-code response PR #10 was closed, and issue #9 was closed. This verifies that tested dispatch/report path, not general ClawSweeper coverage or production reliability.

### Not implemented / unverified
- Copilot plan entitlement and per-repository authorization remain unverified.
- This repository is public; GitHub documents Copilot Automations as available only for private/internal repositories, so the pilot may be ineligible. Repo-scoped automation list/create calls returned HTTP 404; no automation was created.
- The GitHub Actions dispatch requires the repository secret `COPILOT_DISPATCH_TOKEN`, Copilot eligibility, and an end-to-end test. Until enabled and verified, the `copilot-ready` label has no proven execution effect.
- Copilot cloud-agent automation has plan and repository-visibility restrictions; verify eligibility and the supported creation surface before implementation.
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
