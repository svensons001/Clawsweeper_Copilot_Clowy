# Automatic Copilot dispatch report PR (proposal)

## Goal
After a human-approved `copilot-ready` issue is successfully assigned to Copilot, publish a small, auditable report PR without merging it. Copilot's implementation PR remains separate and is still reviewed and merged by a human.

## Recommended design

1. Keep `.github/workflows/copilot-dispatch.yml` as the authorization gate. It already validates the human label action, repository write permission, issue state, prior assignments, and confirmed Copilot assignment.
2. Emit a minimal successful dispatch record only after GitHub confirms the Copilot assignment. Include repository, issue number, workflow run URL, and timestamp; do not include issue body, tokens, secrets, or arbitrary user-controlled text.
3. Have a separate reporter workflow consume only that trusted success record. Do not trigger on arbitrary issue edits, comments, failed runs, or issue text.
4. Generate a deterministic report path/branch keyed by issue number (for example `reports/copilot-issue-<number>.md`). Check for an existing report PR or branch before creating anything; update an existing report instead of opening duplicates.
5. Create a draft PR containing the dispatch result and links to the Actions run, source issue, and Copilot implementation PR when one exists. If no implementation PR exists yet, report that as pending and do not claim completion.
6. Grant the reporter only the minimum permissions needed to write a branch and open a PR. Never grant merge, deployment, or secret-management permissions. Require human review; no auto-merge.
7. On failed/ambiguous assignment or API errors, create no report PR. Preserve the failure in Actions logs and surface the run result for human review.

## Why not report on `issues` events alone?
The `copilot-ready` label event is the authorization signal, not proof that assignment succeeded. A separate PR must only follow a confirmed success to avoid false-positive reports and duplicate PRs on label re-adds or workflow reruns.

## Verification before implementation

- Confirm the chosen GitHub Actions event/artifact handoff is supported and trustworthy across workflows.
- Test successful dispatch, missing/invalid dispatch credential, duplicate label/re-run, Copilot already assigned, and report-PR already exists.
- Verify no issue-controlled text is evaluated as workflow code and no credentials appear in artifacts, logs, report content, or PR metadata.
- Verify the created PR is draft, links the source issue and run, and cannot merge automatically.

## Status
This is a design proposal only. The existing dispatch workflow assigns Copilot but does not create a separate report PR. No new automation or permissions are active until this design is reviewed and implemented.