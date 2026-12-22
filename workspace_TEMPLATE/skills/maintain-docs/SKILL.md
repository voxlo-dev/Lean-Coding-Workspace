---
name: maintain-docs
description: "Use at the docs step of any workflow, once code, assets, structure or user-facing behaviour changed: writes what is now true into the module docs, overview and decisions. Also from close-sprint for the design and product docs, and on request to audit doc quality."
---

# Maintain Docs

Write what became true into `docs/`, in the run that made it true. Judge from your changes which docs are affected *before* opening any; a pure refactor, formatting or test-only change needs none.

| Changed | Goes to |
| --- | --- |
| behaviour, boundary, invariant or gotcha of one module | `docs/{module}.md` (or its folder), per the code paths in `AGENTS.md` → Doc map |
| the same, touching two modules or the whole system; setup, build, e2e driver | `docs/overview.md` |
| a decision was settled, ticket or not | `docs/decisions.md` — number from its counter, 2–4 lines of reasoning |
| a module, doc or convention was added or dropped | `AGENTS.md` |
| assets added, moved, repurposed | `ASSETS.md`, `Used in` accurate |
| a spec was implemented | its **Status** and the acceptance criteria met |
| user-facing interaction | `docs/product/` |
| UI — screens, tokens, components | `docs/design/`: the area's mockup shows the built screen, `Styleguide.html` every token and component in use; designing anew is `ui-design`'s |

`product/` and `design/` may wait for `close-sprint`, which calls this over the whole sprint diff. Skip an optional doc the project doesn't have. `docs/release.md` is the user's and `release`'s.

**Rules**

- **Bar** — only what the code, tests and codegraph don't show, and what is still true in a month. A small change earns a sentence, often none.
- **One home** — a fact two modules need lives in `overview.md` alone. True only on this machine → `maintain-memory`. Bug or todo → a ticket.
- **Present state** — rewrite in place, delete what is obsolete; only `decisions.md` keeps history. No durable doc links into `agent-artifacts/`.
- **New module** — an area with its own rules, not every folder: seed from `~/.agents/project_TEMPLATE/docs/module.md`, add its Doc map row. Past ~300 lines split it per its contract. The first real fill deletes the `CONTRACT` comment.

## Audit — on request only

Grade each doc against the bar: current, non-obvious, concise, actionable. Report per doc — grade, concrete issues, proposed change — and fix only what the user approves.
