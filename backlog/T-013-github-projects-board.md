# T-013 — GitHub Projects as the kanban board

- **Summary:** optional GitHub Projects board that shows a project's tickets and their status — Draft · Backlog · open · active · to test · done — so the board is visible and editable outside the chat
- **Category:** feature
- **Importance:** medium
- **Effort:** XL — shape before building
- **Depends on:** none

## Why

The boards are Markdown indexes (`backlog/backlog.md`, the sprint board) only an agent or an
editor sees. The user wants a real kanban view — on the web, the phone, shared with others — for
the same tickets, without leaving the workflow.

## What

- A project opts in; absent, every workflow behaves exactly as today.
- Every ticket shows on one GitHub Project (v2) board, its status column the one the Markdown board
  carries; a status flip by a workflow lands on both.
- Reached through the `gh` CLI (`gh project …`), per the CLI-over-MCP rule — no MCP server.

## Open questions

- **Source of truth** — Markdown stays authoritative and the Project mirrors it, or tickets become
  GitHub Issues and the files go. Mirror keeps every skill working offline; Issues drop the
  duplicate.
- **Direction** — one-way push from the workflows, or edits on the board flow back (who reconciles,
  when).
- **Call sites** — every status write: `shape`, `open-sprint`, the build workflows' board step,
  `close-sprint`'s carry-over and dissolve, `sprint-autopilot`. One helper skill or a line each.
- **Sprint mapping** — a Project iteration per sprint, a `Sprint` field, or one Project per sprint.
- **Setup** — `project-init` asks and records the Project number in `AGENTS.md`; `gh auth` needs
  the `project` scope.
