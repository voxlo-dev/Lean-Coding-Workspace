# T-020 — One `maintain` skill

- **Summary:** merge `maintain-docs` and `maintain-memory`, and route rule changes to the skill or rule that owns them
- **Category:** refactor
- **Importance:** high
- **Effort:** M
- **Depends on:** `T-014`, `T-015`

## Why

Both skills answer one question: where does this new fact belong? A corrected rule currently lands in
memory and then contradicts the skill it was meant to change.

## What

One pass, each learning to exactly one home:

| Learned | Home |
| --- | --- |
| product or system truth | the module doc or `docs/overview.md` |
| settled decision | `docs/decisions.md` |
| how this project is worked on | project `AGENTS.md` or the repo's own skill |
| domain rule or procedure | the domain master's skill; a plain fact → `DOMAIN-MEMORY.md` |
| personal rule for every project | user-defined rules in the global `AGENTS.md` |
| flaw in a workspace skill | that skill in the workspace repo, live after `workspace-sync` |
| machine- or user-bound fact | memory |

- **Memory holds facts, never rules.** A rule changes at its source; a memory contradicting a skill or
  `AGENTS.md` is moved there and deleted.
- Changing a skill, a domain master or `AGENTS.md` is shown to the user first; docs and memory are not.
- Installed workspace skills are never edited: the next sync overwrites them. The skill needs the clone's
  path — `workspace-sync` records it in System Info. No clone → report the proposed change instead.
- A domain skill projected as a **copy** does not follow its master → update both.
- Nothing learned → the step is skipped without comment.
