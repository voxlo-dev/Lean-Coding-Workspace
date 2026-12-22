# Code-style profiles

What wins when principles collide. Pick one per project and write its rules into the project `AGENTS.md` → **Code style**, adapted to the stack; an area that differs gets its own line (`src/simulation/`: Performance).

## Lean — simplicity beats extensibility

For small apps, tools, prototypes, most solo projects.

- Tolerate duplication until the pattern is clear — usually the third case, and only where the copies change for the same reason.
- No interface, layer or config option without a second real use.
- Standard library and framework before own code, own code before a new dependency.
- A plain function before a pattern.

## Structured — clear boundaries beat fewer lines

For long-lived systems, several contributors, rich domain logic.

- Dependencies point one way; domain logic knows no framework, storage or UI.
- Modules meet through interfaces, passed in from outside; inside a module, call directly.
- A feature resembling an existing one gets one shared abstraction representing both, refactored into that shape rather than bolted on beside it. Real duplication only.
- One reason to change per unit; split by responsibility, not by size.

## Performance — the budget beats abstraction

For game loops, simulation, streaming, large data. Applies to the named hot paths; the rest follows Lean or Structured.

- Name the hot paths and their budget (frame time, latency, memory).
- In them: data laid out for how it is read, batched and pooled; no allocation, no hidden cost.
- Measure before and after; an optimisation without a number goes back out.
- Code that got harder to read says in one comment why.
