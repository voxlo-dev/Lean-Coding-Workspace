---
name: maintain
description: "Use once a run changed code, assets, structure or behaviour, settled a decision, or taught something a later session needs — a gotcha, a correction, a preference, a rule that proved wrong. Puts each into its one home: docs, decisions, the skill or rule that owns it, or memory. Also on request to audit or prune docs and memory."
---

# Maintain

Give everything this run made true exactly one home. Judge from your changes which homes are affected *before* opening any. Nothing learned → skip without comment.

| Learned | Home |
| --- | --- |
| behaviour, boundary, invariant or gotcha of one module | `docs/{module}.md` or its folder, per `AGENTS.md` → Doc map |
| the same across modules; setup, build, e2e driver | `docs/overview.md` |
| a settled decision, ticket or not | `docs/decisions.md` — number from its counter, 2–4 lines of reasoning |
| user-facing interaction · UI · assets | `docs/product/` · `docs/design/` (the area's mockup shows the built screen, `Styleguide.html` every token in use) · `ASSETS.md` |
| a spec was implemented | its **Status** and the acceptance criteria met |
| a module or doc was added or dropped | project `AGENTS.md` → Doc map |
| **rule** — how this project is worked on | project `AGENTS.md`, or the repo's own skill in `.agents/skills/` |
| **rule** — how this domain is worked on | the domain master's skill in `~/.agents/domains/{x}/` |
| **rule** — the user's preference in every project | the user-defined rules in the global `AGENTS.md` |
| **rule** — a workspace skill is wrong or incomplete | that skill in the workspace repo |
| a **fact** about this machine or user, or one no file above holds | memory |
| something still to do | a ticket |

`product/` and `design/` may wait for the sprint's close. Skip an optional doc the project doesn't have; `docs/release.md` is the user's and `release`'s.

## Docs

- Only what the code, tests and codegraph don't show, and what is still true in a month. A small change earns a sentence, often none.
- Rewrite in place, delete what is obsolete; only `decisions.md` keeps history. No link into `agent-artifacts/`.
- **New module** — an area with its own rules, not every folder: seed from `~/.agents/project_TEMPLATE/docs/module.md`, add its Doc map row. The first real fill deletes a doc's `CONTRACT` comment.

## Rules

**A rule changes at its source, never by a memory beside it** — that would silently override the skill. Correct the line that caused the mistake rather than adding a second one; a procedure worth repeating becomes a skill of its own.

- **Show the user the change first**, as old → new; unattended, put it in the report instead.
- **Workspace skills** — never edit the installed copy in `~/.agents/skills/`, the next sync overwrites it. Edit the clone named under **System Info** → Workspace repo; live after `workspace-sync`. No clone there → hand the user the proposed change.
- **Domain skills** — edit the master. A project that projected it in mode `copy` (`AGENTS.md` → Domains) needs its copy updated too.

## Memory

Three scopes, the narrowest that fits: **project** `{home}/projects/<repo>/memory/` · **domain** `~/.agents/domains/{x}/DOMAIN-MEMORY.md` · **global** `~/.agents/memory/MEMORY.md`. Each file exists once and harnesses are pointed at it — never write a copy into an instruction file.

- Facts only, one per entry, absolute dates; `MEMORY.md` is the index, one line each. A subagent reads the repo, not memory: what it needs goes to `docs/`.
- **Prune on every pass** — delete what is wrong or outdated, merge duplicates. An entry that states a rule moves to the rule's home and is deleted here.

## Audit — on request only

Grade docs and memory against the bars above. Report per file — concrete issues, proposed change — and fix only what the user approves.
