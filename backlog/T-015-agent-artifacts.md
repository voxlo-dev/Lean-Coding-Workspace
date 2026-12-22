# T-015 — `agent-artifacts/` and one home for ticket rules

- **Summary:** rename `artefacts/`, add a monthly folder for sprintless work, state ticket operations once
- **Category:** refactor
- **Importance:** high
- **Effort:** M
- **Depends on:** none

## Why

Work without a sprint has no folder today, and `artefacts/` reads like a typo. Ticket mechanics are
repeated across the skills, which blocks a second ticket backend (`T-013`).

## What

- `artefacts/` → `agent-artifacts/`. Not plain `artifacts/`: .NET build output uses that name and common
  `.gitignore` files exclude it.
- `agent-artifacts/{YY-MM}-adhoc/` holds a month's sprintless work, `agent-artifacts/{YY-MM}-{slug}/` a
  sprint. Neither is ever renamed; a new month starts a new folder.
- The ad-hoc folder keeps `done.md`, one line per finished ticket — `release` reads it beside the sprint
  boards for the changelog.
- Create · set status · finish a ticket is described in exactly one place; every skill refers to it.
