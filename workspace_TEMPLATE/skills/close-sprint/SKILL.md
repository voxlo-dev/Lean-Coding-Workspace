---
name: close-sprint
description: "Use to close the active sprint: clear the kanban board (finish or carry over) → optional whole-sprint code review → check the docs → merge to main. Never touches product code, never publishes — that's `release`. Hands off to open-sprint for the next sprint. Invokable directly or via /close-sprint."
---

# Close Sprint

The wrap-up half of the sprint cycle. One run = one **sprint close**: clear the board, optionally review the sprint as a whole, check its docs, integrate to `main`. Close a sprint once its scope is done — planning the next one is `open-sprint`'s job.

**A sprint integrates, it does not publish.** A version spans however many sprints it needs; `release` cuts it from `main` after. Nothing here bumps a version, writes a changelog or tags.

**Leave the product code untouched here.** This skill produces the cleared board and the integration, then hands off; review findings go back as recommendations.

## 0. Detect the mode

Read `AGENTS.md` → **Current sprint**. No `AGENTS.md` → run `project-init` first · `none` → nothing to close, go to `open-sprint` · active sprint → continue.

## 1. Clear the board

Read the board in `agent-artifacts/{sprint}/sprint.md`. A `to test` ticket → the user verifies it now, then **finish** it. Any other not `done` needs the user's call: finish the work now (back to its workflow, then return here), or **carry it over** to `backlog/backlog.md`. Both per `~/.agents/skills/shape/references/tickets.md`; a line left on the frozen board silently disappears.

Then the scope check — **read-light, and the only thing run is the suite:**

- Every `spec_*` in the sprint folder at **Status: done**?
- Tests green: the unit suite passes, and the **whole e2e suite** runs once here — the suite command `docs/overview.md` names, every flow in the index, the sprint's only full pass since each `e2e` run drove just its own change's flows. Red is a finding, never papered over with an earlier green `e2e-report_*`.

**Anything missing → STOP.** List exactly what's open and hand the fix back as a recommendation.

## 2. Code review *(only when the project's version-control rules call for it)*

The one place the sprint gets judged **as a whole**; individual runs only ever saw their own package. **Solo project: off, and don't ask** — run it only on request. Where the rules prescribe review before merge, run it whenever the sprint shipped real feature work or touched shared/core code.

- **Scope:** the cumulative diff against `main` (`main...<sprint-branch>`), not the last commit.
- **How:** the repo's or harness's review command, where one exists. Nothing available → review the diff yourself, prioritised: cross-package seams and duplication first (the classic sprint-level defect per-run reviews can't see), then correctness, then the workspace code-style rules.
- **Report, don't repair.** Findings ranked by severity, the user decides. Anything to fix leaves this skill — `minimal-workflow` for a small fix, `dynamic-workflow` if it needs a spec — then come back.

## 3. Check the docs

Each run wrote its own docs. Over the whole sprint diff, invoke `maintain-docs` for `product/` and `design/`, and for any changed behaviour or settled decision no doc carries yet.

## 4. Integrate

Set `AGENTS.md` → **Current sprint** to `none`, committed with the close. Then **per the project's Version Control rules** (`AGENTS.md`). **Solo default: merge the sprint branch straight into `main`** and say so — no PR, no approval round. Where the rules prescribe the PR flow, open the PR and summarise the sprint in its body.

The frozen sprint folder *is* the record of what shipped — no separate summary doc. `release` composes the changelog from it when the version is cut.

**Then empty `.temp/`** and delete `CHECKPOINT.local.md`, all of it, no age rule — anything still mattering at a sprint boundary is misfiled: a report belongs in `agent-artifacts/{sprint}/`, a flow worth keeping in the test tree, an open point in a ticket.

## 5. Release? *(optional, and usually not now)*

Only where the project publishes. Does this sprint complete a **version's** worth of scope? Yes → `release` · no → sprints accumulate on `main` until one does. Never publishes: skip, don't ask.

## Handoff & boundaries

- **The sprint folder freezes here**, every board line at `done`.
- Produces: the all-done board, the carried-over backlog lines, the docs check, the review findings (if run), the merge/PR to `main`.
- Then → **`open-sprint`** for the next one, in a fresh chat but with no `checkpoint` — the close leaves the repo clean, and **`release`** where step 5 said yes.
- Plans, specs, docs and product code belong to `open-sprint`, `spec-design`, `maintain-docs` and the build workflows.
