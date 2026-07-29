# Cloud and Local Agent Handoff Protocol

GitHub is the shared record between cloud `@Codex` and local Diego.

## Work-order lifecycle

1. Create or locate one issue.
2. Claim the issue before external writes.
3. Work on one issue-specific branch.
4. Record progress and renew the claim while active.
5. Hand off, release, or complete the issue with evidence.
6. Open a pull request and leave merging to Emilio.

## Claim comment

```text
[agent-claim]
agent: codex
runtime: cloud
branch: codex/<issue>-<short-name>
started_at: <ISO-8601 UTC>
lease_until: <ISO-8601 UTC, two hours later>
scope: <one-sentence outcome>
```

Use `agent: diego` and `runtime: local` for Diego. Do not take over an
unexpired claim without an explicit handoff comment from its owner.

## Progress or renewal comment

```text
[agent-progress]
agent: <agent>
runtime: <cloud|local>
branch: <branch>
revision: <commit SHA or pending>
lease_until: <renewed ISO-8601 UTC>
completed: <verified work>
next: <next concrete action>
blockers: <none or concise blocker>
evidence: <tests, checks, screenshots, or links>
```

## Handoff comment

```text
[agent-handoff]
from: <agent and runtime>
to: <agent and runtime>
branch: <branch>
revision: <commit SHA>
status: <current state>
decisions: <material decisions and assumptions>
acceptance_criteria: <remaining testable outcomes>
tests: <commands and results>
blockers: <none or concise blocker>
next: <first action for the receiving agent>
```

## Completion comment

```text
[agent-complete]
agent: <agent>
runtime: <cloud|local>
branch: <branch>
revision: <commit SHA>
pull_request: <URL>
outcome: review-ready
tests: <commands and results>
residual_risks: <none or concise list>
reviewer: Emilio Montemayor
```

## Slack prompts

Use this prompt to start cloud coordination:

```text
@Codex Act as my cloud Chief of Staff for emiliomt/Soteria. Follow the
repository AGENTS.md. Search GitHub for existing work, create or update one
canonical issue, claim it before writes, and stop at a merge-ready pull request.
Queue any private-tool or local-only work for Diego through a GitHub handoff.
```

Use this prompt for a status report:

```text
@Codex Read the open Soteria issues and pull requests. Report active claims,
owners, branches, blockers, stale work, review-ready items, and the next action.
Do not make changes.
```

