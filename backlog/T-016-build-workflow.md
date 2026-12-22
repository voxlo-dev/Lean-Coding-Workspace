# T-016 — `build` workflow

- **Summary:** one outcome-based workflow as the default, `cowork` on the same base, the old pipeline kept as legacy
- **Category:** feature
- **Importance:** high
- **Effort:** L
- **Depends on:** `T-014`, `T-015`, `T-020`

## Why

`dynamic-workflow` loads ~7,700 words of procedure and fixes steps current models decide better
themselves. Weaker and local models still profit from that guidance.

## What

`build` states what must hold at the end, not the way there.

- **Entry, once:** ground in code and docs → ask every product question, and with them the autonomy
  (run through / stop before each commit) → present plan **and** strategy in the chat → user approves.
  Tests, e2e, subagents and review are decided and justified in the strategy, never asked one by one.
- **Then free:** spec, subagents and order are the agent's call. A plan file only when the work spans chats.
- **Stops:** a new product question is always asked, autonomous or not; a material departure from the plan
  needs a new approval. Changes ≲20 LOC skip the entry.
- **Done means:** core behaviour tested, suite green, `maintain` run, ticket finished.
- **`cowork-workflow`** — same entry and done criteria; the user approves each step in the diff.
- **Legacy** — `dynamic-workflow`, `minimal-workflow`, `spec-design` run only when the user names them, for
  local or weaker models. Logic frozen; only paths and docs steps follow V2. `sprint-autopilot` keeps
  resolving against them until `T-001`.
