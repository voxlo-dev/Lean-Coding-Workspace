# Dispatch Guide

<!--
CONTRACT — delete this block on the first real fill, leaving the one pointer line under the title.
Filled live by `dispatch-configurator` on the machine it describes; never from this template's
examples. Read by an orchestrator per run, so every line costs tokens in a run that dispatches:
keep a row only where a wrong guess would cost a failed dispatch, and every note to a clause that
changes a choice — measurements age, dates drift, and neither survives the next model swap.
`{...}` = replace.
Empty guide = no dispatch configured here. That is a valid state: say so and run inline.
-->

Machine-local dispatch configuration for host `{hostname}`, written by `/dispatch-configurator`
from `~/.agents/skills/dispatch-configurator/templates/DISPATCH-GUIDE.md`.

## Rules

- **Same harness only for a whole run** — a second process pays another system prompt, which only
  a whole workflow run on a fresh context buys back; a role inside a run is a native subagent.
- **Dead connector → `BLOCKED`.** Take the fallback this guide names for that role, and if there is
  none, stop. Never fall back to your own model: that puts the strongest context in the run on
  unwalled, untracked work.
- **Only primary-capable agents** (`mode: all` / `mode: primary`). A subagent-only name is accepted,
  warned about, and silently replaced by the default agent — which runs your brief with no wall.
  An unexpected agent in the transcript header is a failed dispatch, not a result.
- **The command carries a pointer, not the payload.** The brief goes to
  `.temp/dispatch/{id}/brief.md` under the working directory and the command names that path — a
  quoted handoff dies at the shell's argument cap, and it belongs inside the working directory
  regardless, since path scoping is what stops the agent reading anywhere else, OS temp included.
- **The brief's shape belongs to the calling workflow**; these four parts are its floor, because the
  agent sees nothing else: absolute working directory · standing constraints from the user and the
  project · the task · paths to its inputs. Pass paths, never inlined content.
- **The verdict stands alone** — stdout's last line, unless the harness entry's **Verdict** puts it
  elsewhere: `DONE` · `NEEDS_DECISION` (question in the report; the caller resumes the session with
  the answer) · `BLOCKED <reason>`. A report, criteria met, concerns go to `report.md` beside the
  brief, the run's own output to `transcript.md` there too — unless **Verdict** names the report's
  place.
- **Sequential, one dispatch at a time.** A local endpoint serves one inference at a time; a free
  tier measures its queue.
- **≥64k context on any model listed below** — the target harness's own system prompt costs ~16k
  before your brief.

## Harnesses

### {harness — name only, no version; a wrapper with its own config is its own entry}

- **Launch:** `{environment prefix · shell init the binary needs · command with placeholders for agent, model, absolute dir, pointer}`
  — or, for a harness whose runs are sessions its app starts from the caller's own, `{session-start tool call with its arguments, pointer as the prompt}`
- **Verdict:** {only where not stdout's last line: where it and the report land, how the caller
  reads the report whole, and any notice that arrives without a verdict — never one}
- **Providers:** {which of the entries below this harness resolves}
- **Resume:** {command continuing a finished session with a new pointer, and how the launch fixes
  the session id it takes — or "none": a `NEEDS_DECISION` there means a fresh dispatch}
- **Agents:** {which agent set is registered here — a dispatch to a name it lacks is BLOCKED — or
  "none — one session takes the whole brief"}
- **Notes:** {"verified on v{x}" — never the version in the heading, or it drifts at the next
  update · sandbox/network needs · where the transcript lands (live view) · traps that make a
  broken run look passing}

## Providers

| Provider | Type | Reached by | Start | Notes |
| --- | --- | --- | --- | --- |
| {local provider} | local | {endpoint; config path holding the key} | {detached start command that survives the call, or "by {wrapper}"} | {load behaviour, hardware ceiling, GPU shared with} |
| {remote provider} | {vendor api · aggregator} | {auth} | — | {cost/limits; same model can cost more here than direct} |

## Models

Notes rank fitness for dispatch, not model quality; a paid key reorders every remote row.

| Name | Key | Provider | Notes |
| --- | --- | --- | --- |
| {model} | {key as the harness resolves it} | {provider} | {one clause on when to pick it, or "untested" — a reader chooses from this, so relative speed and strength, never benchmark figures} |

## Workflow defaults

Role → what runs it. A role absent here has no dispatch: run it inline.

### build

| Role | Harness | Model | Fallback |
| --- | --- | --- | --- |
| package worker | {harness} | {model} | {model, else inline} |
| e2e agent | {harness} | {model} | {model, else inline} |

### adversarial-review

| Role | Harness | Model | Fallback |
| --- | --- | --- | --- |
| reviewer | {harness} | {a top-class model; another family than the author's only by the user's choice} | {model, else a subagent in the author's harness} |

### minimal-workflow

| Role | Harness | Model | Fallback |
| --- | --- | --- | --- |
| full run | {harness} | {model} | {model, else BLOCKED} |

### dynamic-workflow

Optional per run — asked with the autonomy mode, not decided here.

| Role | Harness | Model | Fallback |
| --- | --- | --- | --- |
| full run · orchestrator · spec-design | {harness} | {model} | {model, else BLOCKED} |
| package worker | {harness} | {model} | {model, else BLOCKED} |
| e2e agent | {harness} | {model} | {model, else BLOCKED} |
| docs · other | {harness} | {model} | {model, else BLOCKED} |

