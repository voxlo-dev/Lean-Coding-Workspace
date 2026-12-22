# Skill bundle catalog

Offered by `workspace-sync` step 5, one row per entry. **Maintained by hand:** adding a bundle is
adding a row.

- **kind:** `workflow` runs when the user names its entry skill · `skills` / `agents` are helpers, discovered
  by their own descriptions · `plugin` installs through a target's plugin mechanism, where it has one
- **take:** exactly what gets installed, relative to the source repo; everything else stays behind
- **needs:** tooling to install once per machine · `per project:` setup the bundle's entry skill runs
  and the folder it keeps in a repo

| id | source | kind | take | needs | entry | pick when |
| --- | --- | --- | --- | --- | --- | --- |
| superpowers | https://github.com/obra/superpowers | workflow | `skills/*` minus `using-superpowers`, `diagnosing-superpowers`; strip every `superpowers:` prefix in the copies — their cross-references assume the plugin's namespace; the `superpowers` plugin stays disabled beside it | per project: `docs/superpowers/` | `brainstorming` | strict brainstorm → plan → subagent TDD, heavyweight |
| mattpocock | https://github.com/mattpocock/skills | workflow | `skills/{engineering,productivity}/*`, flattened | per project: `setup-matt-pocock-skills` first — writes an `AGENTS.md` section, `docs/agents/`, its own issue convention | `grill-with-docs` | small composable skills: grill → spec → tickets |
| addy-skills | https://github.com/addyosmani/agent-skills | workflow | `skills/*` minus `using-agent-skills`; each `../../references/{file}` a skill cites → copied into that skill's `references/`, path rewritten to `references/{file}` | — | `spec-driven-development` | full lifecycle with web, perf and security checklists |
| openspec | https://github.com/Fission-AI/OpenSpec | workflow | `skills/openspec-{explore,propose,apply-change,update-change,sync-specs,archive-change}` | `npm i -g @fission-ai/openspec` · per project: `openspec init` → `openspec/` | `openspec-propose` | brownfield changes with living specs: propose → apply → archive |
| bmad | https://github.com/bmad-code-org/BMAD-METHOD | workflow | `skills/*` — ~32 long descriptions, the heaviest entry | `uv` · per project: `bmad setup` → `_bmad/`, `_bmad-output/`; point its `project_knowledge` away from `docs/` | `bmad` | greenfield product work: PRD, architecture, epics, persona roles |
| feature-dev | https://github.com/anthropics/claude-plugins-official | plugin | plugin `feature-dev` | — | `/feature-dev` | guided explore → architect → build → review |
| anthropic-skills | https://github.com/anthropics/skills | skills | `skills/{webapp-testing,mcp-builder,skill-creator}` | — | — | web-app testing, MCP servers, skill authoring |
| frontend-design | https://github.com/anthropics/claude-plugins-official | skills | `plugins/frontend-design/skills/frontend-design` | — | — | distinctive UI craft; `ui-design` uses it where installed |
| hallmark | https://github.com/Nutlope/hallmark | skills | `skills/hallmark` | — | — | UI generation off the template look; pairs with `ui-design` |
| karpathy | https://github.com/multica-ai/andrej-karpathy-skills | skills | `skills/karpathy-guidelines` | — | — | four behaviour rules against common LLM coding mistakes |
| context-mode | https://github.com/mksglu/context-mode | plugin | plugin `context-mode@context-mode` from marketplace `mksglu/context-mode`, its hooks enabled where the target gates plugin hooks · `context-mode@{version}` in the `plugin` list where the target's plugins are npm JS modules, pinned to the version the other targets run · never its routing `AGENTS.md` copy, which replaces the project's · declares always-loaded context: its hooks inject routing per session and intercept tool calls, and on first start it adds a `SessionStart` cache-heal hook to the user settings (script in `{home}/hooks/`) — record both as installed names | Node ≥ 22.5 · never `ctx insight` — a hosted dashboard, its data flow undocumented | — | long sessions heavy on tool output (logs, test runs, browser snapshots) — sandboxes it, returns the relevant slice; hooks in every session, little benefit in use, ELv2 — never recommended, only on explicit pick |
| agency-agents | https://github.com/msitarzewski/agency-agents | agents | `engineering/*`, `testing/*`, converted by its `scripts/install.sh --tool {target}` | — | — | specialist persona subagents for review and testing |

Why each entry is here, and what was rejected: `{workspace}/docs/repo-survey.md` — re-check it
before adding a row.
