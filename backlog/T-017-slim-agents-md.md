# T-017 — Slim global `AGENTS.md`

- **Summary:** cut to 400–500 words, no workflow gate
- **Category:** refactor
- **Importance:** high
- **Effort:** M
- **Depends on:** `T-016`

## Why

Always loaded, ~1,500 words, placed above every agent default, and it forbids starting before a workflow
is chosen — rules for older models override the judgement of newer ones.

## What

- Keeps: user and system info, language, version control, where things live, required capabilities
  (codegraph, context7, `gh`), user-defined rules.
- Goes: workflow gate and table, preflight, the blanket precedence over agent defaults, anything a skill or
  a current model already covers.
- "Abstraction over minimal-diff" moves into the code-style profiles (`T-021`).
- The project `AGENTS.md` template gets the same pass.
