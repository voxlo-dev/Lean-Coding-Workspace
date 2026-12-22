# T-023 — V2 migration, README and diagrams

- **Summary:** move initialised projects to V2 and bring the public docs in line
- **Category:** chore
- **Importance:** high
- **Effort:** L
- **Depends on:** `T-018`, `T-019`, `T-021`, `T-022`

## Why

Existing projects use the V1 layout, and the README describes V1.

## What

- `project-init`'s docs migration: `artefacts/` → `agent-artifacts/` with links rewritten, docs regrouped by
  module, rationale pulled from `sprint-decisions.md` into `decisions.md`, rules in memory moved to their
  owner. With the user, one commit.
- `workspace-sync` removes the skills V2 merged or dropped.
- README, `INSTALL.md`, root `AGENTS.md` and `assets/*.svg` (light and dark) match V2.
