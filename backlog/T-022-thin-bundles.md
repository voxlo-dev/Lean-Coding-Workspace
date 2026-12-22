# T-022 — Thin the bundle catalog

- **Summary:** keep codegraph and context7 as standard, drop most bundles, stop recommending superpowers
- **Category:** chore
- **Importance:** medium
- **Effort:** S
- **Depends on:** none

## Why

Most bundles bring little, and some steer every session: superpowers' `brainstorming` claims all creative
work and its TDD skill every feature, which works against `build`.

## What

- Keep only entries with a clear, non-overlapping use; drop the rest from
  `.agents/skills/workspace-sync/references/bundles.md`, with the reason in `docs/repo-survey.md`.
- No entry whose skill descriptions claim general development work. `workspace-sync` names an installed one
  and offers to remove it.
