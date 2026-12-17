# ClawSweeper + Copilot + Clowy (OpenClaw)

This repository is the public, English-language project log for exploring a safe workflow that connects ClawSweeper, GitHub Copilot, and Clowy running in OpenClaw.

## Current status (2026-12-17)

### Objective
Build a workflow to detect errors in Sven's repositories, let Clowy triage evidence-backed findings, and route eligible coding work to GitHub Copilot. Keep human review and merge control.

### Work completed
- Reviewed the project context and documented the intended scope: repository error detection, Clowy-assisted issue triage, and possible Copilot coding delegation.
- Reviewed ClawSweeper's documented orchestration. It currently uses Codex for read-only review; deterministic project code controls authorization and apply operations. Copilot is not a native ClawSweeper review/coding engine today.
- Checked GitHub's Copilot Cloud Agent documentation. Supported entry points include issues, failed Actions runs, REST API, CLI, MCP, and scheduled/event automations, subject to plan entitlement and repository authorization.
- Identified a key restriction: GitHub's Copilot automations require private or internal repositories. The existing target repositories are public, so that exact automation flow is not available for them as-is.
- Proposed a safe candidate flow: CI/error detector produces an evidence-backed issue → Clowy performs bounded triage → only explicitly eligible/approved work is dispatched to Copilot → Copilot proposes a pull request → a human reviews and merges. Keep ClawSweeper's Codex review separate unless its engine is deliberately adapted.
- Established SSH access to `clowy2brain` (`192.168.1.33`) as user `brain`; verified the remote identity. The host is reachable, but its project files and runtime have not yet been inspected or deployed.
- Created this public repository to maintain the English project log.

### Not done / blockers
- No ClawSweeper code, workflow, GitHub Actions workflow, webhook handler, secrets, or deployment services were changed or installed.
- Copilot plan entitlement and per-repository authorization have not been verified.
- The Copilot automation privacy restriction needs an explicit alternative design or an explicitly chosen private/internal pilot repository.
- SSH reachability alone does not establish that ClawSweeper is installed on `clowy2brain`; inspect the host before making setup changes.

### Next steps
1. Inspect existing ClawSweeper files and runtime on `clowy2brain` without changing the host.
2. Select a low-risk pilot repository whose visibility and Copilot authorization support the chosen trigger.
3. Verify Copilot entitlement and the exact supported dispatch method.
4. Design and review least-privilege permissions, event filtering, duplicate suppression, audit logging, and human approval boundaries.
5. Implement only after the design and repository scope are agreed; test with non-production cases and verify every resulting PR remains human-reviewed.

## Operating principles
- Report observations separately from proposals and completed changes.
- Never publish credentials, private keys, tokens, private source, or raw conversation data here.
- Do not claim automation is live until a real end-to-end test has verified it.
- Keep public GitHub changes local or proposed until explicitly agreed; preserve human review and merge control.
