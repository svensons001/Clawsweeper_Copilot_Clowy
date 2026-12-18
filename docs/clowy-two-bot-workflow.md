# Clowy + ClawSweeper + Copilot: installation and operating workflow

This is a credential-free runbook. It distinguishes the verified webhook receiver from the proposed Copilot issue-to-PR automation; do not describe the latter as live until its end-to-end test passes.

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

This is a design/rollout procedure, not a claim that automation is implemented.

1. A detector reports an exact repository, commit/run link, failed check, concise evidence, and reproduction steps. Exclude secrets and unrelated logs.
2. Clowy classifies the issue as actionable, duplicate, needs-maintainer-input, or not actionable and cites source links.
3. Require a human to approve the exact repository and issue before Copilot dispatch. Do not auto-dispatch ambiguous, security-sensitive, privileged, or externally instructed work.
4. Verify Copilot plan entitlement, repository authorization, and supported dispatch method first. Copilot cloud-agent automation has plan/visibility restrictions; public repositories may not be eligible. If not eligible, use an explicitly chosen private/internal pilot or keep dispatch manual—never bypass the restriction.
5. Give Copilot a bounded task: exact issue, files in scope, acceptance criteria, tests, and an instruction not to change secrets, permissions, deployment, or unrelated files.
6. Copilot may open a PR. Clowy checks issue linkage, scope, test evidence, and risks; it does not merge or enable auto-merge. A human reviews the diff and checks and decides whether to merge.
7. Record only concise, non-sensitive outcomes: issue/PR URL, approval, test result, and remaining work. Add duplicate suppression and audit logging before automating repeated dispatches.

## Acceptance checklist

- [ ] App permissions are minimum-required and repository installation is selected, not all-repos by default.
- [ ] Required events are subscribed.
- [ ] HTTPS URL reaches the intended receiver on the exact webhook path.
- [ ] The same protected secret is configured on both sides.
- [ ] Signed ping and real GitHub delivery receive the expected response.
- [ ] Worker restarts after failure/reboot, remains loopback-bound, and tunnel routes only intended traffic.
- [ ] Copilot plan, visibility, and repository authorization are confirmed.
- [ ] Dispatch is explicitly approved, scoped, and duplicate-safe.
- [ ] Every PR remains subject to human review and merge.

## Verified state (2026-12-18)

- A local ClawSweeper worker was started on loopback behind an existing tunnel and supervised with user systemd, restart-on-failure, and boot enablement.
- Local/public health checks and a signed ping succeeded; GitHub `installation.created` was accepted with HTTP 202.
- This verifies receiver connectivity at test time; it does not establish a production Cloudflare deployment or an implemented Copilot issue-to-PR flow.
- Copilot entitlement and dispatch remain unverified. No credentials, private key material, private hostnames, or private network addresses are recorded here.
