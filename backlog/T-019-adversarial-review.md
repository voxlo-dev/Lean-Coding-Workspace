# T-019 — Adversarial review

- **Summary:** a second agent hunts bugs, the author fixes or refutes, in at most three rounds
- **Category:** feature
- **Importance:** medium
- **Effort:** M
- **Depends on:** `T-016`

## Why

An author model misses its own mistakes. A 2026 study (arXiv 2607.21656; 116 function-level tasks, one
model pair) shows the pairing matters: Claude reviewing Codex raised solved tasks 71.6 → 89.7 %, Codex
reviewing Claude lowered them 91.4 → 82.8 %.

## What

- Own skill, callable alone or from `build`, which proposes it in the strategy for risky changes: auth,
  data migration, concurrency, large scope.
- The reviewer starts with fresh context and never edits code. Each finding names a concrete failure
  scenario, ideally a failing test. The author fixes it or refutes it with evidence.
- Ends when a round confirms nothing new, after three rounds at most; what stays disputed goes to the user.
- Runs through `DISPATCH-GUIDE.md`, which gains a reviewer role (`dispatch-configurator` too). No guide →
  a fresh subagent in the same harness. Another model family only where the guide or the user picks it.
