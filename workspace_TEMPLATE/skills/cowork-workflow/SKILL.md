---
name: cowork-workflow
description: "Use when the user wants to build a change together, hands-on: agreed like `build`, then made in small steps the user reviews in the diff and adjusts, each committed once approved. Needs the user at every step, so never dispatched."
---

# Cowork Workflow

`build` with the user steering every step: **Agree** and **Done** as in `~/.agents/skills/build/SKILL.md`, two differences — no autonomy question, and the plan is cut into **steps, each one diff the user can review in one sitting**.

Per step:

1. **Edit the working tree**, uncommitted — the user's diff view is the review surface.
2. **Hand over** in 2–3 lines: what changed, which files, what to look at. Never paste the diff.
3. **The user adjusts**, by request or in the code. Re-read every file they touched before your next edit; their edits are the standard for style and naming, never reverted. Revise until they OK the step.
4. **Commit it**, so the next diff shows only what is new. A plan that proves wrong is revised in the chat.

Tests, docs and ticket follow after the last step without review; a fix that changes reviewed code gets named. Preferences that recur across the reviews go through `maintain`.
