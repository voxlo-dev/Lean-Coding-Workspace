---
name: open-sprint
description: "Use to plan and open the next sprint via the `shape` skill in sprint-file mode: architecture-aware, optional web research, possible domain switch — then pull tickets from the backlog onto the sprint board with a rough workflow plan, branch, set Current sprint, record decisions. Also the entry point for a brand-new project (nothing to close). Hands off to the build workflows — by checkpoint, autopilot or threads. Invokable directly or via /open-sprint."
---

# Open Sprint

The planning half of the sprint cycle, and the thinking layer above the build workflows. One run = one **new sprint**: plan its scope, open its branch, point the project at it. Architecture *decisions* live here; the architecture *doc* is `maintain-docs`' job once things are implemented.

**Sizing a sprint:** the whole batch that ships together, under one `agent-artifacts/{sprint}/` folder and one branch, spanning many workflow runs — a handful to a few dozen tickets, 1–5 specs (1–10 packages each), 0–3 e2e runs, several minimal-workflow fixes, a few docs passes. Its length is the **user's call**: no time-boxes, no story points.

**Leave the product code untouched here** — this skill produces the sprint file, the branch and the living-context update, then hands off.

## 0. Detect the mode

Read `AGENTS.md` → **Current sprint**.

- **Not scaffolded yet** (no `AGENTS.md`) → `project-init` first, then come back for the first sprint.
- **A sprint is still active** → close it first (`close-sprint`), then return.
- **New project, or no active sprint** → continue. A brand-new project plans **wide** — deep brainstorm + research + domain/stack — and still writes a sprint file rather than an architecture doc.

## 1. Plan the sprint

Invoke **`shape` in sprint-file mode** — it owns the planning dialogue, the architecture/domain decisions, the optional web research, the ticket cut, and (new project) the styleguide-level `ui-design` call. It writes `agent-artifacts/{sprint}/sprint.md`: goal, non-goals, and the board underneath; decisions go to `docs/decisions.md`.

- **Ground it** for `shape`: `backlog/backlog.md` first, then `docs/overview.md`, the docs of the modules in play and `docs/decisions.md`, codegraph if indexed, project memory. For a brand-new project note the target instead and plan **wide**.
- **A plan may already exist** (pasted from a prior chat, a document, tickets already in the backlog) → feed it to `shape` as the basis.

## 2. Pull the scope onto the board

The sprint scope **is** the board — one list, nowhere else.

- Move lines from `backlog.md` **Backlog** (a Draft first needs refining) plus whatever `shape` just cut onto the sprint board at `open`, per `~/.agents/skills/shape/references/tickets.md`.
- **Respect `Depends on`** — pull a ticket only with its dependencies.
- Size it against the sprint's theme rather than ambition. Anything not pulled stays in the backlog; that's the point of having one.
- **Rough workflow plan** — the sprint file's **Pipeline**, whatever the handoff: ticket groups in run order, `Depends on` respected, one workflow each — `dynamic-workflow` (spec-worthy), `minimal-workflow` (the small stuff), `cowork-workflow` (the user builds along) or an installed bundle workflow where it fits better. Strategy, Mode and Status stay `—`.

Get the user's approval on plan, pulled scope **and** workflow plan before moving on.

## 3. Open the branch & update living context

- **Name the sprint** `{YY-MM}-{slug}` — the one name for its branch, its `agent-artifacts/` folder and **Current sprint**. Ask for the slug if unclear. Create the branch, title the chat `{sprint}` per `{home}/adapter/chat-title.md` where it exists.
- **`AGENTS.md`** — set **Current sprint** to it.
- **Record what the planning settled** in `docs/decisions.md`; anything still open is a `decision` ticket on the board.

## 4. Continue — ask

The Pipeline rows run in order, each its workflow; `spec-design` reads the ticket as its requirements basis. Next row = the first with a ticket still `open`. Ask how:

- **Checkpoint** (default) — invoke `checkpoint`, hand off **in a fresh chat** to the first row.
- **Autopilot** — invoke `sprint-autopilot`; it refines the plan, settles every run up front and conducts them unattended.
- **Threads** — only where `{home}/adapter/threads.md` exists and names a tool this session has. This chat stays the sprint's main session: per row, start a thread per that file with the pointer `Run {workflow} on {T-NNN, …} — the user works with you here. No checkpoint.` and give the user its link. The two sessions talk only through that file's tools — no verdict words, no report files. Its board lines moved → propose the next row.

## Handoff & boundaries

- Produces: the sprint file with its board (via `shape`) and workflow plan, the tickets in `backlog/`, the entries in `docs/decisions.md`, the branch, the `Current sprint` update.
- The module docs, specs and product code belong to `maintain-docs`, `spec-design` and the build workflows; `maintain-memory` runs at the workflows' memory step.
