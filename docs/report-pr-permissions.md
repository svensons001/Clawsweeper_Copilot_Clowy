# Permissions for an automatic dispatch report PR

This note scopes permissions for a future implementation. It does not enable any workflow or change repository settings.

## Proposed permission boundary

The existing dispatcher currently declares `issues: read`; its Copilot assignment uses the separate `COPILOT_DISPATCH_TOKEN`. Keep that PAT out of any report-creation job.

A report-PR job would need a separate `GITHUB_TOKEN` with only:

- `contents: write` to create/update the deterministic report branch and file.
- `pull-requests: write` to open a draft PR.
- `actions: read` only if the job queries workflow-run metadata or logs through the Actions API. Prefer passing a minimal success record from the dispatcher so this permission can be omitted.

Do not grant `issues: write`, `administration`, `checks: write`, `deployments`, or `workflows: write`; do not grant merge capability or enable auto-merge. The reporter must never receive `COPILOT_DISPATCH_TOKEN`.

## Trusted handoff and duplicate control

Only the dispatcher can establish that assignment succeeded. A downstream reporter must consume a minimal record emitted after the assignment API confirms the Copilot bot, containing only issue number, workflow run URL, and timestamp. Never interpolate issue title/body/comments into shell, workflow expressions, branch names, or generated executable content.

Use a stable branch/report key per issue and check for an existing open report PR before creating one. On reruns, update the existing report rather than creating another. If the assignment result is missing or ambiguous, do not create a report PR.

## Repository-level prerequisite

GitHub Actions must be allowed to create pull requests using `GITHUB_TOKEN` (repository Actions settings). If that setting is disabled, leave the feature inactive and ask an administrator to enable the narrowly scoped setting; do not substitute a broader PAT.

## Human control

Create a draft PR only. Human review and merge remain required. Report the Copilot assignment as "dispatched" or "pending implementation PR"; do not claim Copilot completed the task until an implementation PR is observed.

## Validation before activation

Test: successful dispatch; missing/invalid dispatch credential; rerun/duplicate label; Copilot already assigned; report PR already exists; failure to create a PR; and issue text containing shell/workflow-looking content. Verify logs, artifact/report and PR metadata contain no credentials or copied untrusted issue text.