# Roll out the workflow to another repository

This repository is the reference implementation. Adding a repository here does **not** install or enable the workflow in another repository. The current implementation uses two repository-local GitHub Actions workflows; it is not yet a centrally hosted reusable `workflow_call` workflow.

## Install the workflow

1. Copy these files from this repository into the target repository, preserving their paths:
   - `.github/workflows/copilot-dispatch.yml`
   - `.github/workflows/copilot-dispatch-report.yml`
2. Review the files and commit them to the target repository's default branch. The dispatch workflow listens for the `copilot-ready` label being added to an issue. The report workflow waits for Copilot assignment, then opens a draft receipt PR. It does not merge or deploy.
3. Install/authorize GitHub Copilot coding agent for that repository and confirm the acting account has an eligible Copilot plan/entitlement.
4. Add the label `copilot-ready` to the target repository. Treat applying this label as approval to start work on that issue.

## Configure credentials and Actions permissions

1. Create a repository-scoped, user-bound GitHub token eligible to assign Copilot to issues. Add it under **Settings → Secrets and variables → Actions → New repository secret** with the exact name `COPILOT_DISPATCH_TOKEN`. Do not commit or print the token. It is not the automatically provided `GITHUB_TOKEN`.
2. In **Settings → Actions → General → Workflow permissions**, enable **Allow GitHub Actions to create and approve pull requests** so the receipt workflow can create its draft PR. Its report job asks only for `contents: write`, `pull-requests: write`, and `issues: read`; the dispatch workflow's default permission is `issues: read`, while its separate user token performs Copilot assignment.
3. Check organization-level Actions policies: they may restrict or override repository settings. Keep all access limited to the target repository.

## Test and verify

Use a harmless, bounded test issue that requests no code, configuration, permission, or secret changes. Have a maintainer with repository write access apply `copilot-ready`, then verify:

- the dispatch Actions run succeeded and the issue shows Copilot assigned;
- the report workflow opens one draft receipt PR with links to the issue and run;
- Copilot's implementation PR, if any, is separate and receives human review.

The receipt proves assignment only, not implementation completion or correctness. Humans review and merge all PRs. Neither workflow merges, deploys, edits secrets, nor grants permissions. Remove/close test artifacts after verification.

## ClawSweeper is a separate setup

These two Actions workflows do not install ClawSweeper or add a repository to its review targets. To include a target repository in ClawSweeper, separately install/authorize its GitHub App for that repository and configure the corresponding ClawSweeper repository profile and event/scheduled review coverage. Follow the [Clowy two-bot runbook](clowy-two-bot-workflow.md); verify the effective app installation and policy for every target repository.
