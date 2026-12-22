# T-014 — Docs by module

- **Summary:** project docs split by module instead of by doc type, templates cut down
- **Category:** refactor
- **Importance:** high
- **Effort:** L
- **Depends on:** none

## Why

An agent works on one area, yet today reads slices of three product-wide files. The templates carry
status mechanics and code overviews a current model reads faster from the code itself.

## What

- `docs/overview.md` — system boundaries, setup, every rule or flow crossing modules (one home, never
  repeated per module). `docs/decisions.md` stays global, each entry carrying its rationale in 2–4 lines;
  `sprint-decisions.md` goes.
- One `docs/{module}.md` per module with **Behaviour · Architecture · Dev**; past ~300 lines it becomes
  `docs/{module}/{behaviour,architecture,dev}.md`.
- A module is an area with its own rules, not every code folder. `project-init` settles the cut with the
  user; the project `AGENTS.md` maps code paths to docs. A small project has only overview + decisions.
- Content bar: intended behaviour, boundaries, invariants, gotchas — what the code does not show. No
  module map, no `draft → partial → current` status.
- Behaviour is written during the build, not collected as spec deltas until sprint close.
- `product/` (Diátaxis), `design/`, `release.md` stay optional.
- Ticket, decision and doc templates simplified along the way.
