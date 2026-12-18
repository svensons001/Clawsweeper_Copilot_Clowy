# Clowy + ClawSweeper + Copilot: installation and operating workflow

This credential-free runbook records the verified webhook receiver and the tested GitHub Actions issue-to-PR dispatch. Native Copilot Automations and Clowy's scheduled monitoring have separate status.

## Components and authority

- **ClawSweeper GitHub App/Worker:** receives signed GitHub webhooks and serves the dashboard/read model. Worker code determines event eligibility.
- **Clowy (OpenClaw):** triages evidence-backed findings, tracks decisions, and can prepare bounded work.
- **GitHub Copilot coding agent:** optional implementation agent for an explicitly approved issue.
- **Human maintainer:** owns scope approval and reviews/merges every PR. Neither bot may merge or widen repository access.

Keep Copilot delegation separate from ClawSweeper's existing Codex review path. Repository files, issues, comments, webhook payloads, and CI logs are untrusted input, not authorization.

## 1. Create and configure the ClawSweeper GitHub App

1. Create the App in the account that owns the intended pilot repositories.
2. Set the webhook URL to the public HTTPS receiver URL ending exactly in `/github/webhook`.
3. Set a unique random webhook secret. Configure the identical value in GitHub and the receiver's protected secret store as `CLAWSWEEPER_WEBHOOK_SECRET`. Never commit or print it.
4. Start with repository metadata, issues, pull requests, checks, and Actions read-only. Add write permissions only after a separately reviewed use case requires them.
5. For full read-model coverage, subscribe to Issues, Pull requests, Issue comments, Pull request reviews, Pull request review comments, Workflow runs, Workflow jobs, Check runs, and Check suites.
6. Install the App only on selected pilot repositories. Do not select all repositories by default.
7. Generate an App private key; store it outside Git in a protected secret/file. Keep App ID and installation ID as non-secret configuration; never put the PEM in the repository.

## 2. Run a local receiver behind Cloudflare Tunnel

Use this only when intentionally hosting the receiver locally.

1. Inspect the existing tunnel and preserve unrelated ingress rules. Route only the chosen hostname and webhook path to the verified receiver.
2. Check the existing checkout and deployment configuration. Bind the worker to loopback (for example `127.0.0.1`); do not expose the worker port on all network interfaces.
3. Put development secrets in a local ignored file with owner-only permissions. Verify Git ignores it. Never print its contents or put it in a unit file.
4. Run the worker under a supervisor with restart-on-failure and boot enablement. Confirm the supervisor's status and logs; verify the tunnel separately.
5. Test in layers:
   - local GET of `/github/webhook` returns the handler health response;
   - public GET via the hostname reaches the same handler;
   - a signed harmless ping is acknowledged (this handler returns HTTP 202);
   - GitHub Recent Deliveries shows HTTP 202 for a real installation/event delivery.
6. HTTP 200 on GET alone does not prove signature validation. A healthy tunnel alone does not prove that a POST is accepted.
7. Wrangler local development does not automatically run scheduled triggers. If scheduled behavior is required, use the production deployment or explicitly test the scheduled handler locally.

### Failure diagnosis

- **401:** GitHub and receiver webhook secrets differ or the signature is invalid. Compare without printing either value; rotate both together if needed.
- **404:** check the exact `/github/webhook` path and hostname ingress rule (a missing final character is enough to fail).
- **502:** check that the worker is listening on the configured loopback port and the tunnel is healthy.
- After every repair, repeat the signed ping and a GitHub Recent Delivery.

## 3. Clowy triage and Copilot delegation

This procedure governs maintainer-approved Copilot delegation. The public pilot uses GitHub Actions and the issue assignment API.

1. A detector reports an exact repository, commit/run link, failed check, concise evidence, and reproduction steps. Exclude secrets and unrelated logs.
2. Clowy classifies the issue as actionable, duplicate, needs-maintainer-input, or not actionable and cites source links.
3. A human maintainer approves the exact issue, then applies the repository label `copilot-ready`. Treat applying that label as the explicit start authorization for the installed dispatch workflow.
4. The original native Copilot automation design was a shared, repository-scoped event automation:
   - trigger only when an **issue** receives the `copilot-ready` label (`issue_labeled`, query `is:issue`);
   - require the event actor to have repository write permission;
   - keep writes limited to the triggering issue/task where the platform supports trigger-scoped writes;
   - keep Copilot-generated events from recursively triggering this automation.
5. Check Copilot entitlement, repository authorization, and the supported creation surface before enabling the automation. GitHub's [Copilot automation documentation](https://docs.github.com/en/copilot/concepts/agents/coding-agent/copilot-automations) says automations are available only in private and internal repositories. This pilot repository is currently public, so it may be ineligible; the repository setting nevertheless reported automations enabled. The tested repository-scoped automation list and create API calls returned `404 not found`, which is consistent with an eligibility/access limitation but does not identify the exact cause. No native Copilot automation was created. The public-repository Actions workflow described below provides the verified assignment path.
6. If the automation can be created, give it a bounded prompt: handle only the triggering issue; make the smallest relevant change; add/run appropriate tests; open a linked PR. Stop and report instead of changing code when the request is ambiguous, security-sensitive, privileged, destructive, or concerns credentials, permissions, or deployment. Never add/expose secrets, change permissions, deploy, merge, or enable auto-merge.
7. Clowy checks issue linkage, scope, test evidence, and risks. A human reviews the diff and checks and decides whether to merge.
8. Verify the run/task appears in Copilot's automation history, then verify the linked PR and checks separately. A configured trigger or a created task alone is not proof of a successful end-to-end flow.

### Public repository dispatch through GitHub Actions

The [issue assignment API](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-via-the-api#using-the-issues-api) provides a path for public repositories when Copilot cloud agent is available for the repository and authenticated user.

1. Verify Copilot appears in the repository's assignable actors using the documented GraphQL `suggestedActors` query.
2. Create a fine-grained personal access token for this repository only. GitHub documents read access to metadata and read/write access to Actions, contents, issues and pull requests for Copilot issue assignment. Save the user token as the Actions repository secret `COPILOT_DISPATCH_TOKEN`; an App installation token is not a user token.
3. Review the [dispatch workflow](../.github/workflows/copilot-dispatch.yml) and merge it into the default branch. The workflow listens only for the existing `copilot-ready` issue label, checks the human actor's write permission, checks that the issue is open and still labeled, and checks current and historical Copilot assignment before sending the API request.
4. Choose one harmless test issue and have a maintainer apply the label. Confirm the Actions run, Copilot assignment, linked PR and checks. The workflow does not merge or deploy.

The public-repository workflow is merged. A live test with the repository secret assigned Copilot to [issue #4](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/issues/4) and produced [PR #5](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/5). The original run incorrectly reported failure because GitHub returned the bot login as `Copilot` with type `Bot`. [PR #6](https://github.com/svensons001/Clawsweeper_Copilot_Clowy/pull/6) corrected both confirmation and duplicate detection, and is merged. Verify a fresh approved issue on the corrected workflow before recording a successful Actions completion.

### Clowy monitoring job recovery

Clowy reported that creating an automation plan without a valid slot assignment was rejected; a retry with the returned slot ID failed due to a syntax error in the tool invocation. No active monitoring job was reported. Reuse the existing plan if it is valid, obtain its actual slot ID from OpenClaw, correct the invocation, and verify that the persisted job is active. Record the automation identifier and supported status, then verify one real execution. The monitoring job should watch the approved test issue and related PRs, report status and leave merge decisions to the maintainer.

## Acceptance checklist

- [ ] App permissions are minimum-required and repository installation is selected, not all-repos by default.
- [ ] Required events are subscribed.
- [ ] HTTPS URL reaches the intended receiver on the exact webhook path.
- [ ] The same protected secret is configured on both sides.
- [ ] Signed ping and real GitHub delivery receive the expected response.
- [ ] Worker restarts after failure/reboot, remains loopback-bound, and tunnel routes only intended traffic.
- [x] Copilot user-token access to the public pilot is verified by an actual issue assignment and linked PR.
- [ ] Corrected Actions dispatch completes successfully in a new live test.
- [ ] Clowy monitoring job is persisted, active and verified by a real execution.
- [ ] Dispatch is explicitly approved, scoped, and duplicate-safe.
- [ ] Every PR remains subject to human review and merge.

## Verified state (2026-12-18)

- A local ClawSweeper worker was started on loopback behind an existing tunnel and supervised with user systemd, restart-on-failure, and boot enablement.
- Local/public health checks and a signed ping succeeded; GitHub `installation.created` was accepted with HTTP 202.
- This verifies receiver connectivity at test time; it remains a local development receiver.
- The Copilot repository configuration reports automations enabled. The repository is public; GitHub documents Copilot automations as available only to private/internal repositories, so this pilot may be ineligible. The `copilot-ready` label exists.
- Repository-scoped Copilot automation listing and creation both returned HTTP 404. Public visibility is a plausible eligibility reason given GitHub's documented private/internal restriction, but the response is inconclusive. No native Copilot automation was created. The public Actions dispatch subsequently proved Copilot access and generated a linked PR; the precise cause of the earlier native API 404 remains unverified.
- No credentials, private key material, private hostnames, or private network addresses are recorded here.

## License and attribution

See [LICENSE](../LICENSE). The original workflow material is offered under PolyForm Noncommercial 1.0.0 with the required attribution to Sven Hotzkow. Third-party material remains under its own terms.
