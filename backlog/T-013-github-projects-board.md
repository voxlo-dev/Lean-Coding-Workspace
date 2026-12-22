# T-013 — GitHub Issues as ticket backend

- **Summary:** a project picks GitHub Issues instead of ticket files, with an optional GitHub Project as kanban board
- **Category:** feature
- **Importance:** medium
- **Effort:** L
- **Depends on:** `T-015`, `T-018`

## Why

The Markdown boards are visible only to an agent or in an editor. The user wants a real kanban view on the
web and the phone, shareable with others.

## What

- **One source per project, no mirroring**, picked in `project-init` and recorded in the project `AGENTS.md`.

  | | `files` (default) | `github` |
  | --- | --- | --- |
  | Ticket | `backlog/T-NNN-{slug}.md` | Issue |
  | Number | `T-NNN` | `#N` |
  | Sprint | board in `agent-artifacts/` | milestone |
  | Finished | line in `done.md` | closed Issue |
  | Kanban | Markdown | GitHub Project, optional |

- `files` keeps `T-NNN`: GitHub assigns `#N` itself, shared between Issues and PRs, so a local `#12` in a
  commit would link to the wrong thing.
- Only the one place describing ticket operations (`T-015`) gains the backend; reached through `gh`.

## Open questions

- Which Issue features (types, dependencies, sub-issues) work in private repos on a personal free account.
- Moving existing ticket files into Issues when a project switches.
