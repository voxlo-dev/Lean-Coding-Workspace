---
name: build
description: "Use for any development work above ~20 LOC — feature, bugfix, refactor — unless the user names another workflow: product questions and an approved plan up front, then the agent works freely towards a fixed definition of done."
---

# Build

Fixed are the agreement before and the result after; the way between is yours.

## Agree — once, up front

1. **Ground** — the code, `docs/overview.md` and the docs of the modules touched (`AGENTS.md` → Doc map), `docs/decisions.md`. A ticket drives this → `active`.
2. **Ask** — everything that is the user's to decide: behaviour, scope, UX, architecture that is hard to reverse. What the code answers is no question. In the same round the **autonomy**: run through, or stop before each commit — unless `AGENTS.md` → **Workflow settings** pins it.
3. **Propose plan and strategy** in the chat, as short as the change allows:
   - what changes where, in which order, what stays out
   - the size: small related tickets share one run; large work is cut into packages, each with an observable outcome and its own commit
   - the strategy, already decided and each choice with its reason: which core behaviour gets tests, e2e or not, and subagents, a spec or mockups only where they pay; `adversarial-review` for a risky change — auth, data migration, concurrency, large scope. The user corrects it, never fills it in.
4. **Get the approval** before touching code.

Work that spans several chats or gets delegated → write the approved plan to `agent-artifacts/{sprint}/plan_{slug}.md` and keep its state current.

## Build

- A new product question is always asked, autonomous or not; carry on with what doesn't depend on it.
- Departing from the approved plan in scope, behaviour or architecture → new approval. Anything smaller → decide, and say so at the end.
- Run the tests you touch while building, the full suite once at the end.
- About five failed approaches to one problem → ask the user, with what you tried.

## Delegate

The approved strategy is the user's go-ahead for subagents; where `~/.agents/DISPATCH-GUIDE.md` exists, it may send work out per that guide.

- Worth it for work that is self-contained and heavy on reading, or would flood your context — each start costs ~30k tokens. Small packages, fixes and docs stay with you.
- Pick the class per `AGENTS.md` → **Subagent model**. Writers run one at a time, readers in parallel.
- Hand a package to a `package-worker`: the path of the plan and the package's name, plus what earlier reports changed. Don't read its code first.
- Take the report as it stands; the full suite at the end is the check. An `advice`, `blocked` or `limit` report is yours to answer: resume the worker, narrow the package, or ask the user.

## Done

- **Core behaviour is tested** — the flows and logic that would hurt if they broke, extending the tests already there; no coverage for its own sake. What can't sensibly be automated, the user gets as steps to check by hand.
- **The suite is green.**
- **`maintain` ran.**
- **The ticket moved** per `~/.agents/skills/shape/references/tickets.md`; what was left out is a ticket of its own.
- **Committed.** Close with what the user must verify or know, not a recap.
