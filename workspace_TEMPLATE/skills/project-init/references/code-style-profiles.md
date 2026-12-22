# Code-style profiles

What wins when principles collide. Pick **one** of Lean, Structured or Performance, and add **UX** where there is a UI. Write the rules into the project `AGENTS.md` → **Code style**, adapted to the stack: its own idioms and names for the patterns. An area that differs gets its own line (`src/simulation/`: Performance).

A pattern is used where it solves a problem the code has now, never because the list names it.

## Lean — simplicity beats extensibility

KISS and YAGNI over DRY. For small apps, tools, prototypes, most solo projects.

- Tolerate duplication until the pattern is clear — usually the third case, and only where the copies change for the same reason.
- No interface, layer or config option without a second real use.
- Standard library and framework before own code, own code before a new dependency.
- **Patterns:** plain functions and modules, composition, a lookup table or passed-in function where a book would use Strategy.
- **Avoid:** Factory for one type, Repository over an ORM, a DI container, an event bus with one listener.

## Structured — clear boundaries beat fewer lines

SOLID, and DRY for real duplication. For long-lived systems, several contributors, rich domain logic.

- Dependencies point one way; domain logic knows no framework, storage or UI.
- Modules meet through interfaces, passed in from outside; inside a module, call directly.
- A feature resembling an existing one gets one shared abstraction representing both, refactored into that shape rather than bolted on beside it.
- One reason to change per unit; split by responsibility, not by size.
- **Patterns:** Ports & Adapters at external systems, Dependency Injection, Repository, Strategy for real variants, Factory where creation has rules, Observer or domain events between modules, Command for undo and queues, State for real state machines.
- **Avoid:** Singletons and service locators, inheritance for reuse, an interface per class, pass-through layers.

## Performance — the budget beats abstraction

For game loops, simulation, streaming, large data. Applies to the named hot paths; the rest follows Lean or Structured.

- Name the hot paths and their budget (frame time, latency, memory).
- In them: data laid out for how it is read, processed in batches; no allocation, no hidden cost.
- Measure before and after; an optimisation without a number goes back out.
- Code that got harder to read says in one comment why.
- **Patterns:** Object Pool, struct-of-arrays or ECS, Flyweight, Dirty Flag, Spatial Partition, Ring Buffer, cache with an explicit limit.
- **Avoid:** per-item events and virtual calls, deep inheritance, lazy chains (LINQ, streams) inside the loop.

## UX — the user's effort beats the implementation's

Joins whichever profile was picked. Look and tokens are `docs/design/Styleguide.html`'s; this is behaviour.

- Every action answers visibly; loading, empty, error and disabled states are built with the feature, not after it.
- One primary action per screen, the rest grouped by relevance, details on demand.
- The same thing looks and behaves the same everywhere: existing component first, then the platform's convention, a new one last.
- Undo before confirmation; ask only before what cannot be undone.
- Usable by keyboard and touch, with visible focus and readable contrast.
- **Patterns:** inline validation, undo toast, optimistic update with rollback, skeleton for known layouts, an empty state offering the first step.
- **Avoid:** dialog on dialog, a gesture as the only way, a disabled control without its reason, an error without a way out.
