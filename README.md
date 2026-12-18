# ClawSweeper + Copilot + Clowy (OpenClaw)

<p align="center"><img src="docs/assets/clawsweeper-logo.png" alt="ClawSweeper logo" width="120"></p>

This repository documents and tests a human-gated workflow connecting GitHub Issues, GitHub Copilot coding agent, and Clowy running in OpenClaw.

The workflow is designed to be extensible beyond human-initiated steps: additional non-human actors and system-to-system interactions can be connected through explicit, event-driven interfaces and narrowly scoped permissions. Such integrations remain subject to the same approval, audit, and safety boundaries; extensibility does not mean they are already implemented or authorized by default.

### Applying this workflow to other repositories

This repository is the reference implementation; adding a repo here does **not** automatically install or enable the workflow elsewhere. For each target repository, install the two workflow files (or later switch to a centrally maintained reusable workflow), configure its own `COPILOT_DISPATCH_TOKEN` secret, authorize Copilot for that repository, enable GitHub Actions PR creation, and create/retain the `copilot-ready` label. Then run a harmless test issue and verify assignment plus the receipt PR before using it for real work. Keep access repository-scoped and review each target repo's effective organization Actions policy. ClawSweeper's GitHub App/review configuration is a separate rollout and must also include each target repository.


**Runbook:** [Clowy two-bot installation and operating workflow](docs/clowy-two-bot-workflow.md)

## Components and agent roles

- **ClawSweeper (local/offline service):** self-hosted review and maintenance bot. It ingests GitHub events and scheduled candidates, maintains review records, and applies policy gates. Model-backed review is proposal-only; GitHub writes happen only in a separate guarded lane.
- **Clowy (OpenClaw):** coordinating assistant that reviews evidence, triages findings, and routes only human-approved, bounded work. Clowy does not replace ClawSweeper policy or authorize merges.
- **GitHub Copilot coding agent:** optional implementation agent for an approved issue; its implementation PR is separate from the dispatch receipt and requires human review.
- **Human maintainer:** owns approval, scope, review, and merge decisions.

The local ClawSweeper webhook receiver, ClawSweeper review engine, Clowy, and GitHub Actions dispatch are distinct components. A successful signed webhook ping proves only receiver availability, not Copilot dispatch or implementation quality.

## What the repository currently does

When a human with repository write access adds the `copilot-ready` label to an open issue:

1. `.github/workflows/copilot-dispatch.yml` validates the label event, human approver permission, issue state, and prior Copilot assignment.
2. It assigns the issue to Copilot using the configured `COPILOT_DISPATCH_TOKEN`. Duplicate/replayed dispatches are skipped.
3. `.github/workflows/copilot-dispatch-report.yml` waits for the Copilot bot to appear as an assignee. Once confirmed, it opens a **draft dispatch-receipt PR** with the issue and Actions run links.
4. Copilot works on its own implementation PR separately. Humans review and merge implementation/report PRs; neither workflow merges or deploys.

The dispatch receipt means **assignment was confirmed**, not that implementation is complete. If assignment cannot be confirmed, no receipt PR is created.

### Verified smoke test

- Issue [#9](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/issues/9) exercised the `copilot-ready` flow.
- Copilot assignment was confirmed; the reporter automatically opened draft PR [#11](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/11).
- Copilot's separate response PR [#10](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/10) was closed after confirming it contained no code changes.
- The test requested no code, configuration, permission, or secret changes. The implementation and receipt PRs still require human review.

## Per-repository setup required

For **each repository** where this workflow will run:

1. Install/authorize the Copilot coding agent for that repository and confirm the account has the required Copilot plan/entitlement.
2. Add the Actions secret `COPILOT_DISPATCH_TOKEN` with an eligible user-bound GitHub token that can assign Copilot. Never commit or print its value.
3. Under **Settings → Actions → General → Workflow permissions**, enable **Allow GitHub Actions to create and approve pull requests**. The report job requests only `contents: write`, `pull-requests: write`, and `issues: read`; it does not approve or merge.
4. Keep both workflow files in `.github/workflows/` and ensure GitHub Actions are enabled.
5. Create or retain the `copilot-ready` label. Only apply it to a clear, bounded issue that a maintainer has approved.

Organization-level Actions policies may restrict these settings; an organization policy can override repository configuration. Verify the effective setting in the target repository. `COPILOT_DISPATCH_TOKEN` is separate from the automatically issued `GITHUB_TOKEN`.

## Boundaries and limitations

- The label is the human approval gate; labeling is an external side effect that starts Copilot work.
- Dispatch/report workflows do not merge PRs, deploy, edit secrets, or grant permissions.
- Receipt PRs contain only fixed status text and links; they do not copy arbitrary issue content.
- Copilot's implementation PR is distinct from the receipt PR and requires its own review.
- Clowy is not automatically watching every repository; any upstream ClawSweeper/Clowy intake or triage integration must be configured separately.
- The local Wrangler webhook worker is a separate integration and is not a production Cloudflare deployment.

## Security and attribution

Never commit credentials, private keys, tokens, private source, or raw conversation data. Keep repository scope least-privilege. The original workflow and documentation are offered under [PolyForm Noncommercial License 1.0.0](LICENSE).

Required Notice: Copyright (c) 2026 Sven Hotzkow.

Third-party material remains under its own applicable terms.

Made with [OpenClaw](https://openclaw.ai)
