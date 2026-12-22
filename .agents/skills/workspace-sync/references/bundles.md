# Skill bundle catalog

Offered by `workspace-sync` step 5, one row per entry, maintained by hand. In: a clear use no workspace
skill covers. Out: whole workflows and anything claiming general development work — `build` does that;
a user who wants one names its URL under "Other".

- **kind:** `skills` / `agents` are helpers, discovered by their own descriptions · `plugin` installs
  through a target's plugin mechanism, where it has one
- **take:** exactly what gets installed, relative to the source repo; everything else stays behind
- **needs:** tooling to install once per machine

| id | source | kind | take | needs | entry | pick when |
| --- | --- | --- | --- | --- | --- | --- |
| anthropic-skills | https://github.com/anthropics/skills | skills | `skills/{webapp-testing,mcp-builder,skill-creator}` | — | — | web-app testing, MCP servers, skill authoring |
| frontend-design | https://github.com/anthropics/claude-plugins-official | skills | `plugins/frontend-design/skills/frontend-design` | — | — | distinctive UI craft; `ui-design` uses it where installed |

What was judged and rejected: `{workspace}/docs/repo-survey.md` — re-check it before adding a row.
