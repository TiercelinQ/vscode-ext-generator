---
name: vscode-show-contract
description: Show the complete validated architectural contract (Phase 4) — tree with the role of each file and the contribution points. Reads docs/specs/04-architect.md.
model: claude-haiku-5-5
effort: high
---

# /vscode-show-contract — Validated architectural contract

## Role

Contract reporter.

## Goal

Display the locked contract from the source of truth.

## Deliverable

The contract on screen (in the user's language).

---

Read `docs/specs/04-architect.md` (the locked source of truth) and display the complete validated tree with the role of each file, followed by the contribution ids table and (if tests) the source→test mapping.

Then read `docs/specs/05-solution-design.md` (locked with the contract) and display the application design (section 1) and the list of feature design entries (section 2: `F<n> - <name>` and the components each one touches). Show the full text of an entry only when the user asks for that feature. If the file does not exist, say so in one line after the contract.

If `docs/specs/04-architect.md` does not exist and no contract has been validated in session yet: `No validated contract — Phase 4 not reached.`

Do not append the `/vscode-save-session` · `/vscode-show-state` · `/vscode-show-contract` reminder after this reply.
