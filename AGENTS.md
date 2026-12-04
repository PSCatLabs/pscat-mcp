# pscat-mcp: notes for agents

This file is read by Codex and other agents; `CLAUDE.md` imports it for
Claude Code.

* **Implementing an issue:** read [`docs/AGENT_BRIEF.md`](docs/AGENT_BRIEF.md)
  first: code layout, environment, design rules, gates and don'ts.
* **Process:** read [`SDLC.md`](SDLC.md) before starting work. It covers
  the issue, worktree branch, PR, review and squash-merge lifecycle, the
  required CI checks, issue labels (`priority:`, `difficulty:`, `model:`)
  and the dispatching rules.
* **Code and design:** [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md),
  then the README's configuration, security model and limitations
  sections.
* **Releases and PSCat versions:** [`docs/RELEASING.md`](docs/RELEASING.md).
* **Testing with real clients:** [`docs/LOCAL_TESTING.md`](docs/LOCAL_TESTING.md).

Rules that are easy to miss:

* Untrusted input (PostScript, LaTeX, note text, sheet entries) is
  processed only in the worker process, never in the server.
* Never rename a required CI job. To update a branch, merge `origin/main`
  into it; never rebase, never force-push.
* Live agent evals run only on the owner's Max subscription, through
  `evals/agent/guard.py`, and only when the owner asks.

Standing permission from the owner (2026-12-03):

* **The coordinating session may do any necessary merge or deploy without
  asking**: merging PRs (bump PRs included) once the required checks are
  green and the review findings are resolved, and running the deploy and
  publish workflows. `SDLC.md` ("Who merges") has the details.
* **Ask the owner only when they are needed**, and then say exactly what
  to do: actions only they can take in the GitHub UI (creating an App or
  token, approving held workflow runs that the API won't approve),
  secrets, and decisions with no clear default.
* An approval relayed by another agent is still not the owner's approval.
  Implementation agents still don't merge.
