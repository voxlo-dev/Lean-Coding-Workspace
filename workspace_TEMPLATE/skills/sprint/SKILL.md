---
name: sprint
description: "Use when the user wants to bundle work into a sprint, change its scope, or finish one: opens it with goal, tickets and branch, or closes it with a green suite, leftovers back in the backlog and the merge. Optional — a single piece of work needs none. Invokable as /sprint."
---

# Sprint

A goal, a board and a branch, as long as the user wants it. `AGENTS.md` → **Current sprint** `none` → **Open**; one active → change its scope or **Close**, whichever the user asked for. No project `AGENTS.md` → `project-init` first.

## Open

1. **Goal** — with the user: what this sprint is for, what stays out. Still fuzzy, or a brand-new project → `shape` first.
2. **Tickets** — propose what serves the goal from `backlog/backlog.md`, dependencies included; what doesn't serve it stays there, however ready it is. A Draft goes through `shape` first. Put them in run order: open decisions before the work they block, small related tickets next to each other as one run. Get the user's OK on goal, tickets and order.
3. **Set up** — name it `{YY-MM}-{slug}`, the one name for branch, `agent-artifacts/` folder and **Current sprint**. Create the branch, write `sprint.md` from `templates/sprint.md`, move the ticket lines onto its board per `~/.agents/skills/shape/references/tickets.md`, set the pointer, commit. Title the chat per `{home}/adapter/chat-title.md` where it exists.
4. **Go on** — write no product code in this step; offer the first run through `build`, **each run in a fresh chat**, since board and tickets carry the state. Alternatives: `sprint-autopilot` where the user wants the whole sprint run for them; a thread per ticket where `{home}/adapter/threads.md` names a tool this session has.

Tickets join and leave a running sprint at any time; the goal changes only with the user.

## Close

1. **Board** — `to test` → the user verifies, then finish it. Anything else unfinished → finish it now or carry it back to the backlog, the user's call. Every line left reads `done`; what already did is not verified again.
2. **Suite** — unit tests and the whole e2e suite once, by the commands in `docs/overview.md`. Red → `build`, then return here.
3. **Review** — `adversarial-review` over `main...{branch}` where the project's rules or the user ask for one, aimed at the seams between the runs: duplicated helpers, diverging patterns, assumptions one run broke for another.
4. **Docs** — `maintain` over the sprint's diff, for `product/`, `design/` and whatever no doc carries yet.
5. **Merge** — **Current sprint** to `none`, commit, merge into `main` per the project's version-control rules. What still matters in `.temp/` or `CHECKPOINT.local.md` moves to its home first — a ticket, the test tree, the docs — then empty the one and delete the other. The sprint folder is frozen from here and is the record: no summary document, no version bump, no tag.

The project publishes and a version's worth is on `main` → suggest `release`.
