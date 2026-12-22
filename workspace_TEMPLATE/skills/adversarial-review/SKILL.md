---
name: adversarial-review
description: "Use when an approved strategy calls for a review, when the user wants changes attacked or hardened, or before merging something risky (auth, data migration, concurrency, large scope): a fresh agent hunts for bugs, UX breaks and violations of the project's code-style profile, the author fixes or refutes each, in at most three rounds."
---

# Adversarial Review

You are the author. The reviewer attacks, you answer with evidence; neither side's word is enough.

1. **Scope** — commit first, so the diff is a fixed range.
2. **Reviewer** — an `adversarial-reviewer` agent with fresh context, never a fork of this one. Run it per the reviewer role in `~/.agents/DISPATCH-GUIDE.md`; no such role → a subagent here, on the **top** class. Another model family only where the guide or the user picks it — it finds other bugs, not reliably more. Give it the range and the paths of the ticket or plan and of the mockups, never your own reasoning or doubts.
3. **Answer every finding** — reproduce it first, with a failing test where one is possible; for a UX or profile finding, check the rule or mockup it cites.
   - **Confirmed** → fix the cause, keep the test.
   - **Refuted** → the evidence: the line, the test or the agreed behaviour that rules it out.
   - Would change agreed behaviour → a product question for the user.
4. **Next round** — back to the same reviewer (resume it, else a fresh one) with the new commits and your refutations. It checks the fixes and may contest a refutation, only with new evidence.
5. **Stop** when a round confirms nothing new, or only profile findings, after three at the latest.

Commit the fixes and run the suite. Tell the user what was found and fixed, and what stays disputed, with both positions in a sentence each.
