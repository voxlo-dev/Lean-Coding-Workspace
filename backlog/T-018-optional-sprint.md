# T-018 — Optional sprint

- **Summary:** a sprint is goal, board and branch, handled by one short skill
- **Category:** refactor
- **Importance:** high
- **Effort:** L
- **Depends on:** `T-014`, `T-015`

## Why

The sprint cycle plans in more detail than it pays for and is mandatory for feature work.

## What

- One `sprint` skill replaces `open-sprint` and `close-sprint`. Open: goal, tickets, branch. Close: suite
  green, open tickets back to the backlog, merge. No pipeline table, no Behaviour context, no batched docs.
- Tickets join or leave a running sprint at any time. No sprint → work lands in the ad-hoc folder.
- `shape` drops its sprint-file mode down to that frame; `release` composes from sprint boards and `done.md`.
