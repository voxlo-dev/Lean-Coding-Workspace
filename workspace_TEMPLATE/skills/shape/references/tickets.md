# Tickets

The one home of ticket mechanics; skills name the operation (**create · status · finish**) and follow it from here.

A ticket is one unit of work, what and why, open decisions included. A fix done on the spot needs none.

## Create

Copy `../templates/TICKET_TEMPLATE.md` → `backlog/T-NNN-{slug}.md`, the number from **Next ticket** in `backlog/backlog.md`, then increment that; numbers are never reused. The file stays there until finished and stays editable throughout.

Index it on **exactly one** board, as one line with its Summary verbatim; moving it deletes the old line:

| Board | Where | Meaning |
| --- | --- | --- |
| `backlog/backlog.md` | **Draft** | captured, not ready; any effort |
| | **Backlog** | refined, effort S–L, ready to pull |
| | **Active** | in work without a sprint · token `active` or `to test` |
| `agent-artifacts/{sprint}/sprint.md` | **Board** | in the sprint · token `open`, `active`, `to test` or `done` |

## Status

Picked up → `active` · implemented and committed → `to test` · verified by the user or an e2e run → **finish**. Flip the word, leave the rest of the board alone. Unfinished at sprint close → back to **Backlog** or **Draft**.

## Finish

1. Its durable truth stands in `docs/` — behaviour in the module doc or `overview.md`, a settled decision in `decisions.md`.
2. Record the line without its link: in a sprint on the board as `done` · without one appended to `agent-artifacts/{YY-MM}-adhoc/done.md` (created with the heading `# Done — {YY-MM}`; the month it is finished in), removed from **Active**. `release` composes the changelog from both.
3. Delete the ticket file; git keeps it.
