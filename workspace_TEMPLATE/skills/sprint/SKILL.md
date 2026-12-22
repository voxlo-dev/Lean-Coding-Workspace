---
name: sprint
description: "Use when the user wants to bundle work into a sprint, change its scope, or finish one: opens it with goal, tickets and branch, or closes it with a green suite, leftovers back in the backlog and the merge. Optional — a single piece of work needs none. Invokable as /sprint."
---

# Sprint

A goal, a board and a branch, as long as the user wants it. `AGENTS.md` → **Current sprint** `none` → **Open**; one active → change its scope or **Close**, whichever the user asked for. No project `AGENTS.md` → `project-init` first.

## Open

1. **Goal** — with the user: what this sprint is for, what stays out. Still fuzzy, or a brand-new project → `shape` first.
2. **Tickets** — propose what serves the goal from `backlog/backlog.md`, dependencies included. A few are enough; the rest can join later. Get the user's OK on goal and tickets.
3. **Set up** — name it `{YY-MM}-{slug}`, the one name for branch, `agent-artifacts/` folder and **Current sprint**. Create the branch, write `sprint.md` from `templates/sprint.md`, move the ticket lines onto its board per `~/.agents/skills/shape/references/tickets.md`, set the pointer, commit. Title the chat per `{home}/adapter/chat-title.md` where it exists.
4. **Go on** — offer the first ticket through `build`, here or in a fresh chat; `sprint-autopilot` where the user wants the whole sprint run for them; a thread per ticket where `{home}/adapter/threads.md` names a tool this session has.

Tickets join and leave a running sprint at any time; the goal changes only with the user.

## Close

1. **Board** — `to test` → the user verifies, then finish it. Anything else unfinished → finish it now or carry it back to the backlog, the user's call. Every line left reads `done`.
2. **Suite** — unit tests and the whole e2e suite once, by the commands in `docs/overview.md`. Red → `build`, then return here.
3. **Review** — `adversarial-review` over `main...{branch}` where the project's rules or the user ask for one.
4. **Docs** — `maintain` over the sprint's diff, for `product/`, `design/` and whatever no doc carries yet.
5. **Merge** — **Current sprint** to `none`, commit, merge into `main` per the project's version-control rules. Empty `.temp/`, delete `CHECKPOINT.local.md`. The sprint folder is frozen from here.

The project publishes and a version's worth is on `main` → suggest `release`.
