# AGENTS.md

Agent-agnostic project guide — the single source for domain, structure and code style. `README.md` is for users, this file for contributors and AI agents.

## Domains

{Installed domains, one row each — what `project-init` rebuilds the projection from.
Delete the section for a project with none.}

| Domain | Skills mode | Covers |
| --- | --- | --- |
| {`~/.agents/domains/{x}/`} | {link \| copy} | {the part of this repo it speaks for} |

## Project outline

{what this is, in one or two sentences — the system itself is `docs/overview.md`}

## Build / test / run

- Build: {cmd}
- Test:  {cmd}
- Run:   {cmd}
- Version: {every file + field carrying the version — `release` reads this; delete if the project never publishes}

## Conventions

{defined by the user}

### Code style

**Profile:** {Lean · Structured · Performance — what wins when principles collide; exceptions per area} {· UX, with a UI}

{its rules, adapted to the stack}

{format: `{command}` — run on the changed files before every commit · conventions from `project-init`'s interview, defaulting to those of the domains above}

## Workflow settings

{Optional — what no run should re-ask here: autonomy (run through / stop before each commit), e2e off, a fixed review rule. Delete if unused.}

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

{`none`, or the active sprint `{YY-MM}-{slug}` — its folder in `agent-artifacts/` and its branch. Set and reset by `sprint`.}
