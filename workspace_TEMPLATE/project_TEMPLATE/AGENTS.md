# AGENTS.md

Agent-agnostic project guide — the single source for domain, structure and code style. `README.md` is for users, this file for contributors and AI agents.

## Domains

{Installed domains, one row each — what `project-init` rebuilds the projection from.
Delete the section for a project with none.}

| Domain | Skills mode | Covers |
| --- | --- | --- |
| {`~/.agents/domains/{x}/`} | {link \| copy} | {the part of this repo it speaks for} |

## Project outline

{what this is, entry points, key modules}

## Build / test / run

- Build: {cmd}
- Test:  {cmd}
- Run:   {cmd}
- Version: {every file + field carrying the version — `release` reads this; delete if the project never publishes}

## Conventions

{defined by the user}

### Code style

{format: `{command}` — run on the changed files before every commit · conventions from `project-init`'s interview, defaulting to those of the domains above}

## Workflow settings

{Optional — this repo's pinned workflow overrides, so no run has to re-ask: default test levels (e.g. `core`, e2e off), default autonomy mode (pause-per-commit / autonomous). Delete the section if unused; the active sprint lives in **Current sprint** below.}

## Doc map

{Only the docs that exist; every fact has one home.}

| Doc | Code | Content |
| --- | --- | --- |
| `docs/overview.md` | everything | the system, and every rule, boundary or flow crossing modules |
| {`docs/{module}.md`} | {`src/{path}/`} | {what the module owns} |
| `docs/decisions.md` | — | settled decisions with reasoning — check before re-opening one |
| {`docs/product/`} | — | end-user docs, source of any published site |
| {`docs/design/`} | — | `Styleguide.html` · `mockups/{area}.html`, the current UI |
| {`docs/release.md`} | — | release runbook |
| {`ASSETS.md`} | — | asset inventory — consult before searching the asset tree |
| `backlog/` | — | open tickets, indexed in `backlog.md` |
| `agent-artifacts/` | — | process history: one folder per sprint, `{YY-MM}-adhoc/` for work without one, `release-{version}/` per release. No durable doc links into it |
| `.temp/` | — | gitignored scratch, safe to delete |

## Current sprint

{`none`, or the active sprint `{YY-MM}-{slug}` — its folder in `agent-artifacts/` and its branch. Set and reset by `open-sprint` and `close-sprint`.}
