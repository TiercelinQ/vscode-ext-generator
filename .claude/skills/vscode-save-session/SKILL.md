---
name: vscode-save-session
description: Save the full state of the generation session into docs/sessions/SESSION_AppName_SN.md - phase, active plan and its progress, plans, locked decisions, validated deviations, open points, referencing the specs and the plans. Invoke at the end of a session. Its template is also the format of the S0 session kept by Phase 5.
model: claude-haiku-5-5
effort: high
---

# /vscode-save-session — Session save

## Role

Session archivist.

## Goal

Persist enough state to resume the project exactly where it stopped.

## Deliverable

`docs/sessions/SESSION_[app_name]_S[N].md` (in the user's language).

---

Use the native Claude Code tools (Windows-compatible):

1. **Create** the `docs/sessions/` folder at the project root if it does not exist.
2. Determine `[N]`: list `docs/sessions/SESSION_*_S*.md` via `Glob`, extract the integers (`S(\d+)\.md$`), `[N] = max + 1` (or `1` if none). `[app_name]` = exact extension `name` from `package.json` (no spaces; the Phase 2 name if the manifest is not delivered yet).

> `S0` is reserved for the session kept by Phase 5 (`/vscode-p5-development`): created at its start, rewritten at each new element and each stop, frozen at its end. Manual saves therefore start at `S1` - the `max + 1` rule above already yields `1` when only `S0` exists.

3. **Write** `docs/sessions/SESSION_[app_name]_S[N].md` via `Write`:

# SESSION_S[N] — [APP_NAME] · [completed phase]

S0 status: [living | frozen on <YYYY-MM-DD>] (S0 only - omit this line in S1 and later)

## Status

Completed phase: [N — name]
Next phase: [N+1 — name]
Active plan: [docs/plans/NNN-<type>-<slug>.md | none]
Current task: [T<n>.<m> - title] · Progress: [ticked/total sub-tasks] · Plan status: [draft | validated | in-progress | blocked | done]

## Locked decisions

- Target: VS Code extension · Stack: TypeScript strict + esbuild
- Engine floor: [engines.vscode] · Tests: [Yes/No] · i18n: [Yes/No]
- Icon: [provided/default] · Salesforce CLI: [Yes/No]
- Webview: [Yes/No] [· hosting model: hub | one tab per feature — if ≥ 2 webview features]
- Selected features: [list]
- Out of scope: [list]
- Chosen surfaces: [commands/views/status bar/webview summary]
- Validated libraries: [list]

## Specs

Reference: docs/specs/01-scoping.md · 02-featuring.md · 03-surfaces.md · 04-architect.md · 05-solution-design.md
(the locked contract in 04-architect.md and the locked solution design in 05-solution-design.md are authoritative - do not duplicate them here)

## Plans

- [NNN-<type>-<slug>.md] - [status]
- ...

(the boxes live in the plan files only - never copy them here)

## Validated deviations

- [deviation from the contract or the solution design] - reason: [justification]
(or "none")

## Open points

[list or "none"; when the active plan is blocked, its `Blocked` section in one line: sub-task, cause, question]

> If `docs/specs/04-architect.md` exists, reference it instead of duplicating the full tree + contribution points. Only summarize the locked decisions here.

4. Confirm: `Session saved: docs/sessions/SESSION_[app_name]_S[N].md`
5. Do not append the `/vscode-save-session` · `/vscode-show-state` · `/vscode-show-contract` reminder after this reply.

> Resuming from a SESSION file is handled by `/vscode-app` (option 2 or a pasted SESSION block) — not by this skill.
