---
name: gold-wanted-agent-handoff
description: Use when starting, continuing, pausing or finishing any Gold Wanted repository task that needs durable GitHub issue tracking, branch handoff or agent continuity.
---

# Gold Wanted agent handoff

Use the repository as the durable memory. The first-read rules are `AGENTS.md`; the Caramel baseline is `docs/CARAMEL-DIGITAL-STUDIO-RULES.md`; the active board is GitHub issue #2; the documentation tracker is issue #3; the chronological local record is `docs/AGENT-LOG.md`.

## Start of work

1. Read `AGENTS.md`.
2. Read the narrowest applicable repository-local skill and the relevant document under `docs/`.
3. Confirm the canonical repository and current branch. Do not assume a restored directory is a Git checkout.
4. Read the latest entry in `docs/AGENT-LOG.md` and the active comments on GitHub issue #2.
5. Comment on issue #2 before editing. State the agent/session date, starting commit, branch, scope, intended files, validation plan and approval gate.
6. Create or switch to a descriptive review branch. Never work directly on `main`.
7. Record `REMOTE_STATE`, `HANDOFF_STATE`, `ISSUE_STATE`, `LIVE_STATE`, `CONFLICTS` and `AUTHORIZED_SCOPE` in the handoff before editing.

## During work

Keep changes small and inspectable. Update issue #2 when the scope, risk, branch or validation plan changes. Record decisions that another agent would otherwise have to rediscover. Independently verify commits, pushes, issue comments, validators, deployments and previews before calling them complete. Do not put credentials, tokens, customer data or private form submissions in issues, logs or repository files.

When investigating a failure, record the observed evidence, the hypothesis, the minimal test and the result. Do not record an unverified conclusion as fact.

## Handoff or pause

Before leaving the task, append one dated entry to `docs/AGENT-LOG.md` and comment on issue #2. Include:

- branch and starting/current commit;
- remote, handoff, issue, live, conflict and authorised-scope state;
- files changed and the purpose of each change;
- validation run, including failures and environmental limitations;
- preview, pull-request or review links;
- final commit and open pull request;
- unresolved risks and explicit approval gates;
- the exact next action for the next agent.

If no commit exists, say so. If work is incomplete, say what is safe to keep and what must not be used. If the task ends because of token, runtime or environment limits, record the stopping point immediately rather than reconstructing it later.

## Release boundary

This skill records work; it does not authorise release. Lily Godden must explicitly approve the specific release before anything is merged to `main`. A handoff is not approval, and a green local check is not approval.

## Required handoff shape

Use this compact comment structure:

```text
START / HANDOFF — YYYY-MM-DD
Branch: ...
Starting/current commit: ...
Scope: ...
Files: ...
Validation: ...
Review links: ...
Final commit: ...
Open PR: ...
Unresolved: ...
Approval gate: ...
Next action: ...
```
