# T-021 — Code-style profiles

- **Summary:** `project-init` sets a design profile that settles conflicts between principles
- **Category:** feature
- **Importance:** medium
- **Effort:** M
- **Depends on:** none

## Why

Models know DRY, KISS, YAGNI and SOLID; what they lack is which one wins in this project.

## What

- **Lean** — duplication is fine until the pattern is clear; no interface without a second use.
- **Structured** — clear layers, dependencies through interfaces; for long-lived systems.
- **Performance** — data-oriented, no allocation in the hot path, measure before optimising.
- The global rule V1 had — one shared abstraction over a second similar feature, for real duplication only — belongs to **Structured**.
- One profile per project, exceptions per area (Lean with Performance in a Unity game loop), 3–5 rules each,
  written to the project `AGENTS.md`. An existing codebase: propose the profile its code already shows.
