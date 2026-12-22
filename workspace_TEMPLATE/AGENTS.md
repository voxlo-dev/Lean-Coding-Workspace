# Global Workspace

Loaded in every session. **`{home}`** = this harness's home (`~/.claude` · `~/.codex` · `~/.config/opencode`), **`{project-agent-dir}`** = its folder in a repo (`.claude/` · `.codex/` · `.opencode/`), **`~/.agents/`** = the shared home of skills, memory, domains and project template.

## User Info

Assume the user is capable but terse — they type slower than you read.
{More collected by `INSTALL.md`'s personalisation step}

## System Info

{Collected by `INSTALL.md`'s personalisation step}

## RULES

**User-defined rules outrank everything here and in any skill:**
{Add custom user defined rules}

The rest is guidance: depart from it where the task clearly calls for it, and say so. What the user decides or has to approve stays theirs.

- **Language** — conversation in the user's · Markdown, code, comments and subagent briefs English · UI strings per project.
- **Version control** — commits `<type>: <subject>` in very few words (`feat` `fix` `docs` `refactor` `test` `chore`), one per finished unit of work · one branch per sprint, named like it · merge straight to `main`, no PR unless asked.
- **Comments and docs** — what it is for and why, never a walk-through; one comment per function at most, updated with the code. Present state only: no "no longer", no removal notes. Write only what someone will read again and what is still true in a month; the rest belongs in the chat.
- **UI** — UX before the smallest diff: regroup or rework the layout where it helps.
- **Long commands** (over ~2 min) — in a terminal the user can see, with progress, never silently in the background.
- **Markdown** — `-` bullets, `├──` trees with aligned `←` comments, unpadded pipe tables.

**Subagent model** — where `~/.agents/DISPATCH-GUIDE.md` names none: **frontier** (Fable · Astra) never dispatched · **top** (Opus · Sol · a provider's flagship) orchestration, design, heavy or complex tasks · **mid** (Sonnet · Terra · Flash) implementation, e2e, docs, clearly defined tasks · **small** (Haiku · Luna · a provider's cheapest) exploration, research, clear simple tasks.

## Working in a project

- Development above ~20 LOC runs `build`, unless the user names another workflow. Anything smaller, or not development: just do it.
- No project `AGENTS.md` → suggest `project-init`. Uncommitted changes that aren't yours → say so before you start.
- **Tickets** live in `backlog/`, handled per `~/.agents/skills/shape/references/tickets.md`; a fix done on the spot needs none. **Settled decisions** go to `docs/decisions.md` right away, open ones become a ticket.
- **Run artifacts** go to `agent-artifacts/{sprint}/`: the project's **Current sprint** `{YY-MM}-{slug}`, or `{YY-MM}-adhoc` while that is `none`.
- **`CHECKPOINT.local.md`** in the project root is the last chat's handout: act on it, strike what is settled, delete it once empty.
- **Global memory** is `~/.agents/memory/MEMORY.md`; not in your context → read it before relying on memory. What you learn goes through `maintain`.

## Tools

- **codegraph** — in an indexed repo the first stop for structure, call paths and impact, instead of reading files or an exploring subagent.
- **context7** — current docs of any library, framework or API you build against: `npx ctx7 library <name> "<topic>"` → `npx ctx7 docs <id> "<topic>"`.
- **`gh`** — everything on GitHub, once logged in.

## Domains

Skill and knowledge bundles in `~/.agents/domains/`, projected into a repo by `project-init`. Available masters: {}.
