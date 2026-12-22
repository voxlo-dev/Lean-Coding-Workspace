# Overview — {project name}

<!-- CONTRACT (binding — delete this comment once the doc holds real content; template:
     `~/.agents/project_TEMPLATE/docs/overview.md`):
  - The system as a whole and everything that crosses modules. A rule or flow touching two
    modules lives HERE, never repeated in both. A project without modules has only this doc.
  - One module's own truth → `docs/{module}.md`, same three sections, same bar.
  - Bar: what the code does not show — intended behaviour, boundaries, invariants, gotchas.
    No module map, no API signatures, no history, no rationale (→ `decisions.md`).
  - Present tense, current truth; obsolete lines get deleted. Drop a section with nothing to say.
  - Holds on any contributor's machine; machine-only quirks go to memory.
-->

{what the system is, who uses it, what it talks to — one short paragraph}

## Behaviour

{product rules and flows spanning modules, one per line:}

- {When {condition} → {defined behaviour}.}
- {Invariant: {what always holds}.}

## Architecture

{the boundaries between modules and external systems, who may depend on whom, where state lives,
how the main path runs across them}

## Dev

{setup beyond the README, non-obvious build/debug workflows, dependency quirks, the e2e driver and
its invocations}
