# Spec — {feature name}

Date: {YYYY-MM-DD} · Status: {draft | approved | done} · Tickets: {`T-NNN`, … it implements — else —}

Feature spec for `dynamic-workflow` — the *Pflichtenheft*, written by `spec-design`
(template: `~/.agents/skills/spec-design/templates/SPEC_TEMPLATE.md`).
**A throwaway artifact**: the docs step moves what holds into `docs/`. Keep it lean and implementation-facing.

## Goal / problem

{what we're solving and why; the user value}

## Scope

- **In:** {what this feature includes}
- **Out:** {explicitly not included}

## Approach

{the chosen approach in a few sentences, including how components wire together for the main
path; link the module doc if relevant.}

## Behaviour delta

{the rules, invariants and interaction contracts this spec adds or alters; the acceptance criteria
below are their testable form, the docs step writes them into the module doc.}

## Components

{the units touched/added — purpose, interface, dependencies. Implementation guidance.}

## UI / mockups

{only for a feature with a UI — invoke `ui-design`. Link the area mockups in `docs/design/mockups/`
it extended or added, and name what this feature changes on them; never inline.}

## Strategy

Decided by `spec-design`; the pipeline follows it without re-deciding.

- **Testing:** {none | smoke | core | light-tdd | strict-tdd} · **e2e:** {no | automation | agent}
- **Test scope:** {which modules / components the tests must cover — not concrete tests}
- **Smoke script:** {if smoke — path of the committed smoke script the package writes & the happy path it covers, e.g. `test/smoke/{feature}.*`; else —}
- **Delegation:** {inline | delegated}
- **e2e test case:** {if e2e, link the handoff file `agent-artifacts/{sprint}/e2e_{feature}.md`}

## Implement packages

1. **{package name}** — {what it builds} · ticket: {`T-NNN` or —} · files: {paths & symbols to read/touch}
   - [ ] {observable outcome that makes this package done}
   - [ ] {…}

## Acceptance criteria

The testable form of the **Behaviour delta**, for the feature as a whole — each rule/invariant
above should map to a check. Per-package criteria live with their package.

- [ ] {observable, testable outcome}
- [ ] {…}

## Open questions

{unresolved points; remove when none. A decision settled while specifying goes to
`docs/decisions.md`; one still open becomes a `decision` ticket, linked here.}
