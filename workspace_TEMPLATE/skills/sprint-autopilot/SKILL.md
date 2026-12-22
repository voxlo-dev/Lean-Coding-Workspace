---
name: sprint-autopilot
description: "Use to run a whole sprint from one conductor chat: plans inline up front (sprint, every question settled, sprint-wide UI design, an automation pipeline the user approves), then dispatches each pipeline run as its own headless harness process or app session and relays escalations up to the user. Needs a full-run row per dispatched workflow in ~/.agents/DISPATCH-GUIDE.md. Invokable directly or via /sprint-autopilot."
---

# Sprint Autopilot

A conductor above the sprint. **Plan** talks with the user and front-loads every decision; **Conduct** holds only the sprint file, reports and open questions, while each workflow run builds in a fresh context. The sprint file is the whole state — any chat resumes from it.

**Requires** `~/.agents/DISPATCH-GUIDE.md` with a `full run` row in the section of each workflow the pipeline dispatches, plus its Rules, Launch, Verdict and Resume. Missing → say so, offer `/dispatch-configurator`, stop; without it, `sprint` and `build` still do the work by hand.

## 0. Detect the phase

Read `AGENTS.md` → **Current sprint**, then its sprint file.

- No active sprint, or one whose file has no **Pipeline** → **Plan** (an open sprint starts at step 2).
- Pipeline approved → **Conduct** at its first row not `done`.

## Plan — inline, with the user

1. **Open the sprint** — run `sprint` → **Open** without its last step: this skill continues.
2. **Settle everything up front** — no run may need the user for what could be asked now. Per pulled ticket, walk what `spec-design` would ask — scope in/out, success criteria, the approach where a real choice exists, constraints — and write the answers into the ticket. Every open decision on the board gets settled now (`docs/decisions.md`); one that cannot be stays a `decision` ticket, and the rows depending on it wait behind it.
3. **Design the sprint's UI in one pass** — invoke `ui-design`: the styleguide if missing, then every UI ticket worked into the area mockups it touches, all in one review. Link those mockups in each ticket's **Links**; runs build against it and design nothing new.
4. **Write the pipeline** — a **Pipeline** section above the board in `sprint.md`, rows in run order, `Depends on` respected:

   ```markdown
   | # | Tickets | Workflow | Strategy | Mode | Status |
   | --- | --- | --- | --- | --- | --- |
   | {n} | {`T-NNN`, …} | {dynamic-workflow · minimal-workflow · manual} | {preset · e2e no/automation/agent · delegation — or —} | {auto · review — or —} | {pending · running {session} · done · blocked · manual} |
   ```

   - **Workflow** per row: `dynamic-workflow` or, where small, `minimal-workflow` — `build` agrees with the user, a dispatched run cannot; `manual` for what the user does or verifies by hand, `cowork-workflow` rows included — never dispatched.
   - **Fill each row** — every dispatch pays a cold start, so related tickets share one, aiming at a size in ticket effort (S = 1 · M = 2 · L = 4): **minimal row ~L**, **dynamic row ~XL = 8** (2 L · 4 M · 8 S).
   - **Strategy** per dynamic row: testing preset, e2e no/automation/agent, delegation — decided as `spec-design` steps 3–4 would, here once for the whole sprint.
   - **Mode**: `auto` — the run writes a lean spec nobody reviews · `review` — the run stops at its spec for the user. Default `auto`, `review` where the user wants to see the *how*.
   - Present it, revise until the user approves, commit sprint file, tickets and mockups, continue with Conduct.

## Conduct — one run at a time

Per row, in order, skipping `manual` and rows waiting on an unsettled decision:

1. **Brief** — fill `templates/run-brief.md` into `.temp/dispatch/{sprint}-{n}/brief.md`.
2. **Launch** per the `full run` row of that workflow's guide section, in the background with a session id the guide's Resume can address. Pointer: `Dispatched run, unattended — follow {brief path}.` Set the row to `running {session}` and commit **before** launching — that line is what a fresh chat resumes from.
3. **Never wait blind** — the harness notifies on exit or turn end; besides, wake every **15 min** and check the transcript still moves. Stalled → stop it and treat as `BLOCKED`.
4. **Verdict** — where the guide's Verdict puts it, else the last stdout line; a notice without one is no verdict, back to step 3. Details in the report — `report.md` beside the brief, or where the guide's Verdict puts it. **No recaps:** the user gets one line per verdict — row, verdict, what needs them — never a restated report:
   - `DONE` → check the report against the board (its tickets at `to test` or `done`) and its docs and memory line — missing → resume the run for them; its test state stands, never re-run. Then row `done`, riding with the next commit, and the next row.
   - `NEEDS_DECISION` → the escalation chain's top: answer from what the plan settled — sprint file, decisions, tickets — else ask the user, with the run's options and recommendation. A spec review under `review` mode goes to the user with its path. Write the answer to `answer-{k}.md` beside the brief; a settled decision also goes into `docs/decisions.md` and sharpens its ticket. Resume the session per the guide's Resume, back to step 3.
   - `BLOCKED` or no verdict → read the report and `git log`; then resume with guidance, re-dispatch with a narrowed brief, or set the row `blocked` and capture a ticket, holding back its dependents. **Never take the work over yourself** — reaching for a source file is the signal to re-dispatch or ask.
5. **No checkpoint** — never on your own initiative; the sprint file is the state, so a fresh chat resumes at step 0. Only the user's request runs `checkpoint`.

**Wrap up** — every row `done`, `blocked` or `manual`: tell the user only what waits for them — `to test` tickets to verify, `manual` rows, blocked rows with their tickets. closing the sprint stays the user's call.
