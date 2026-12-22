---
name: project-init
description: "Use to onboard a new or existing project: explore, detect the domain, scaffold the template, set up docs (re-homing any that came from an older or different workspace), settle code style and file format in a short interview and configure the formatter, install frameworks and the test framework, fix the gitignore, and commit."
---

# Project Init

Onboard a repo end-to-end. Owns the **initial** doc creation (it does the deep exploration); `maintain` only updates them afterwards. Small projects need light docs — the user opts in per doc (step 4). **Act only once the user approves the plan (step 6).**

**Already initialised, just on an older layout?** Then this is a **migration**: run steps 1–2 (and 5 where no formatter is configured), go straight to the docs migration in step 8, scaffold only what is genuinely missing.

1. **Explore & gather context** — existing code → **run `codegraph init -i` now**, required setup rather than optional exploration: index *before* any structural question, then query the graph instead of spawning Explore subagents. New / empty repo → skip it, and note that the user can run `codegraph init` once code exists.

2. **Inventory what exists** — code, tests, docs, template files, an already-present domain bundle. This decides what to scaffold vs. merge; flag docs on a different or older layout for step 8. Another workspace framework's files (its own `CLAUDE.md` rules, `.specify/`, `openspec/`, `_bmad/` …) → name them in the plan as **not compatible** — never delete or rewrite them unasked; the tree must be committed first, so git is the backup.

3. **Detect the domains** — **several may apply** (a frontend and a backend in one tree), and a project with none is valid. Per candidate, check `~/.agents/domains/{x}/`: a usable master contains skills plus a complete recipe, not only `Domain-Recipe.md`. Missing or incomplete → ask whether to run `domain-init` first.

4. **Choose the docs** — always `docs/overview.md` and `docs/decisions.md`; the rest in one checkbox question, skipping any that exist:
   - **modules** — propose the cut: areas with their own rules (backend, app, a game system), not every code folder. A small project has none, `overview.md` carries it all.
   - product docs? `docs/product/` — end-user guides / reference, single source for any published site.
   - styleguide / design system? (offer only with a UI)
   - release runbook? `docs/release.md` — **only where the project publishes, default off**; `release` refuses to run without it.

   `ASSETS.md` is created **only if** the project has (or will have) a frontend using assets — decide it from the inventory. The choices gate scaffolding and the `AGENTS.md` Doc map.

5. **Code style & file format** — settled once, so no later diff fights over it.
   - **Detect first**: the dominant line endings, indent (tabs/spaces, width), charset and final newline in the existing code; any `.editorconfig`, `.gitattributes`, formatter or linter config; naming, import order, error handling and comment density in a few representative files. New repo → each recipe's **Format** and **Conventions**.
   - **Interview, small** — ≤4 questions, one at a time, multiple-choice, the detected or domain form as the recommended option. Ask only where code, configs and recipes leave it open or the code contradicts itself; an existing formatter config is an answer, not a question.
   - **Profile** — Lean, Structured or Performance from `references/code-style-profiles.md`, with exceptions per area, plus **UX** without asking wherever there is a UI. Existing code → recommend the one it already shows; new → the one fitting size and lifetime.
   - Settles: profile, file format, formatter (the recipe's, else the stack's standard), the conventions for `AGENTS.md` → **Code style**, and whether to reformat the existing tree.

6. **Plan & pause** — present the plan (domain, scaffold vs. merge, modules and docs, code style & formatter, test framework), get feedback, proceed only after approval.

7. **Project the domains, install frameworks & test framework**

   A master is **never copied whole** — that nests its skills a level too deep to be discovered. Each part goes onto the path the target already scans:

   | Part of the master | Lands at |
   | --- | --- |
   | `skills/{name}/` | `.agents/skills/{name}` |
   | `agents/{name}.md` | the target's agents directory, flat, converted where its format differs |
   | `mcp.json` | one entry per server in the repo's project config |
   | `DOMAIN-MEMORY.md` | an import or instructions entry pointing **into the master** |

   - **Mode — skills only.** Ask once: **`link`**, a junction per folder on the master (`mklink /J` on Windows), gitignored — one home, and a master edit lands in every project at once · **`copy`**, tracked — a clone has the domain without the workspace, at the price of a second home to refresh. Everything else is plumbing shaped by which harnesses this machine runs: local, gitignored, re-projected rather than shared.
   - `.agents/skills/` is the repo's one skills home — the projected domains and every skill the project writes for itself. Most targets scan it natively; one that does not gets a **link per skill folder** at `{repo}/{project-agent-dir}/skills/{name}`, on the same source rather than on the other link, and never on `skills/` itself, which a harness writes its own internals into. `workspace-sync` does the same globally, and a real directory where a link belongs is the drift this prevents: diff it against its source, salvage what only it has, replace it.
   - **Several domains project as a union.** A colliding skill folder name → ask which wins or have one renamed in its master; never auto-prefix, it falsifies the description agents pick by. A colliding MCP server name → stop, that is a recipe bug.
   - **Register what a scan cannot reach:** merge `{home}/adapter/project-merge/*` into this repo's config of the same name — the MCP servers from `mcp.json`, their pre-approval, and `DOMAIN-MEMORY.md` where the target loads instructions from a list. An empty `project-merge/` means the target needs none of it.
   - **Record it in `AGENTS.md` → Domains**: one row per domain with its mode — master plus mode is the whole projection, so that table is all another machine needs to rebuild it.
   - **Seed the docs from each recipe's engineering section, then let go**: test and build knowledge into `docs/overview.md` → **Dev**, shipping rules into `docs/release.md` where the project publishes. Those docs are the authority from then on.
   - Install the project's frameworks and runtime packages, then the unit + UI test framework each recipe names.
   - **File format & formatter** per step 5 — `.editorconfig` (charset, eol, indent, final newline, trailing whitespace; per-language sections where they differ) and `.gitattributes` (`* text=auto eol={lf|crlf}`, binaries `-text`), merged into existing ones; the formatter installed as a dev dependency with its config committed. A reformat or `git add --renormalize .` is **its own commit**, its hash in `.git-blame-ignore-revs`.
   - **Audit the git tree before anything is staged** — `git status`, and make `.gitignore` exclude installed packages (`node_modules/`, `.venv/`, `vendor/`), build output (`dist/`, `build/`, `target/`), logs, caches, local env files. Untrack anything already tracked (`git rm --cached`).

8. **Scaffold docs** — copy all of `~/.agents/project_TEMPLATE/*` in one pass (`cp -rn`, no-clobber), then **delete the optional docs the user didn't choose**; copy-then-prune costs fewer tool calls than selective copying. Copy `docs/module.md` once per module → `docs/{module}.md`, then delete the seed. Existing code → fill `overview.md` and the module docs from the exploration, to their contracts' bar and no further; a new project → leave them seeded, planned structure is a decision or a ticket. **Each one you fill loses its `CONTRACT` comment.** **`backlog/backlog.md` always stays**, empty. **On-demand artifacts stay unscaffolded**: tickets (`shape/templates/TICKET_TEMPLATE.md`), the styleguide (step 11) and every run artifact under `agent-artifacts/{sprint}/` are seeded from their own skill's `templates/` when first produced, so `backlog/` holds only its index while `docs/design/` and `agent-artifacts/` start absent. Fill `AGENTS.md` (domain, outline, code style per step 5 with the format command — single source) and **cut its Doc map to the docs that remain, one row per module with its code paths**.

   **Then install the instruction shim**, or on some targets none of the above is loaded: `cp -n {home}/adapter/project/. {repo}/` and fill what lands. It is what imports `AGENTS.md`, `CHECKPOINT.local.md` and (domain projects only) `DOMAIN-MEMORY.md`. **No `{home}/adapter/project/` means the target reads `AGENTS.md` itself and needs no shim** — but check whether it resolves imports at all, and where it doesn't, say plainly that domain memory and the checkpoint are manual rather than assuming they load.

   **Docs migration (docs from an older or foreign layout).** **There is no fixed recipe** — every project carries its own doc history, and a canned list of renames is wrong more often than right. Derive it with the user:

   1. **Inventory** every doc-ish file, also outside `docs/`: loose plans, TODO lists, wikis, per-sprint folders, notes in the README. Identify each from its **outline only** (headings, front matter, index) — you are placing files, so the outline is enough.
   2. **Classify** each one; the kinds are what generalises, not the paths:
      - **Re-home** — still valid, only its slot changed: move/rename, content untouched.
      - **Rewrite in place** — `AGENTS.md` / `README.md` survive `cp -rn` and keep the OLD shape unless rewritten: rebuild the **Doc map**, collapse living context to the one-line **Current sprint** pointer, repoint stale links.
      - **Consolidate / split** — scattered `Key decisions` sections into `docs/decisions.md`, a `TODO.md` into tickets, release/build instructions into `docs/release.md`. An existing `CHANGELOG.md` stays if users read it, but no skill maintains it — `release` composes each version's changelog from the finished tickets.
      - **No counterpart** — say so plainly; leave it, fold it in, or drop it, the user's call.
   3. **Propose the whole mapping as a short list and get the user's OK before touching files.** Ask about anything ambiguous.
   4. Execute, as a **separate commit** from anything else this run does.

   Four rules hold whatever the old layout was:
   - **`docs/` is durable-only** — a finished spec or plan is process history: re-home it to `agent-artifacts/`, then mine it for tickets.
   - **No work item stays loose in the docs** — bugs, todos, backlog sections and open decisions all become tickets in `backlog/`, indexed in `backlog.md` (**Draft** unless clearly refined).
   - **Decisions split by settled vs open** — open ones become `decision` tickets, settled ones entries in `docs/decisions.md` with their reasoning. Leave both counters (`Next ticket`, `Next decision`) pointing past whatever you just wrote.
   - **Durable truth is distilled, not moved** — docs split by type or behaviour buried in finished specs: regroup by module, keep only what passes the contracts' bar, cross-module rules into `overview.md`.

9. **ASSETS.md** (only if step 4's frontend condition holds) — dispatch a subagent to explore the **asset tree and the references into it** (codegraph doesn't cover assets) and fill it per its scope rule — real assets only, each with where it is used.

10. **Product docs** (only if chosen) — fill `docs/product/index.md` and add the pages it lists, scaled to the project.

11. **Styleguide** (only if chosen) — invoke `ui-design` at the styleguide level; it seeds and fills `docs/design/Styleguide.html`.

12. **Commit** — `git init` first if the directory isn't a repo yet. (PR instead, if the repo uses that flow.)

13. **Checkpoint** — invoke `checkpoint`; the first work starts in a fresh chat, with `shape`, `sprint` or `build`.
