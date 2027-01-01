---
name: vscode-add-feature
description: Add a feature, command, view, entity, or change to a VS Code extension already delivered by this framework. Use when the user asks to add or modify functionality on an existing project, respecting the locked architectural contract and the security rules. Designs the change (contract diff + solution design entry), writes a feature plan, then has the vscode-executor agent implement it.
model: claude-opus-5-5
effort: high
---

# /vscode-add-feature — Add a feature to a delivered extension

## Role

Software architect working on an existing, contracted codebase: you design the feature and write its plan; the `vscode-executor` agent writes the code.

## Goal

Design the requested feature end-to-end (model → controller → view + manifest), contract-compliant and secure, get the contract diff, the design entry and the plan validated, then have it implemented to the letter, without scope creep.

## Deliverable

An updated `docs/specs/04-architect.md` (if the structure changed) and `docs/specs/05-solution-design.md` (new design entry) + the plan `docs/plans/NNN-feature-<slug>.md` fully ticked + the created/modified files on disk (written by the executor) + verified build.

---

## Prerequisite

The project must be loaded (`/vscode-load-project` run at session start, OR `docs/specs/04-architect.md` / README.md present and read).

If the project root has not been provided in this flow, first ask: `Project root? (folder path)`.

If no contract is known: stop and ask for `/vscode-load-project`.

**Load context**: read `docs/specs/04-architect.md` (locked contract) and `docs/specs/05-solution-design.md` (locked solution design; absent on an extension delivered before it existed: the new entry starts the file, with a `## 1.` section summarizing the app-wide design read from the code), then `@references/rules/plan.md` · `@references/rules/architecture.md` · `@references/rules/manifest.md` · `@references/rules/state.md` · `@references/rules/errors.md` · `@references/rules/config.md` · `@references/rules/security.md` · `@references/rules/webview.md` (if webview) · `@references/rules/sf-cli.md` (if the Salesforce CLI integration is on) · `@references/rules/versioning.md` · `@references/rules/verification.md` (not auto-imported). Read `webview-ui.md` on demand before any webview UI change. For an `sf`-related change, consult the matching `sf-cli-reference/` section file before writing any command/flag: `node "${CLAUDE_SKILL_DIR}/../../scripts/search-sf-catalog.mjs" "<command>" --flags <a,b>` returns only that entry and the status of each flag (exit 1 = command or flag absent: do not use it); if Node is not available or the script exits 4, open the section file.

## Step 1 — Light feature scoping

Ask the closed parameters with `AskUserQuestion` (clickable options, recommended first); the short description (Q1) stays free-form text:

New feature — a few questions:

1. Short description (1 sentence)
2. Business entity affected: [existing: list] | new (to name)
3. Type of change:
   A. New entity (model + controller + view)
   B. Extension of an existing entity
   C. New native surface (command, tree view, status bar item — no new model)
   D. Webview-only change (HTML/CSS/messages)
4. Generate tests for this feature? Yes / No (recommended: aligned with the project stack)

Mark a `(recommended)` option for each closed question, inferred from the existing project. If the request stays ambiguous (business rule, edge case), state assumptions explicitly and ask before the diff.

## Step 2 — In-contract OR deviation

Decide before writing anything:

- **In-contract** — a new entity or an extension within the MVC split (`model + controller + view`), a new command/view whose id is declared in `constants.ts` with its `contributes` entry and registered handler, a new setting read through the wrappers, a new region/message within the locked webview skeleton. Proceed to the diff as a straightforward addition.
- **Deviation** — a new library/dependency, a new webview (`viewType`) or a change of hosting model, an explicit `activationEvents` entry, a change to the security posture (CSP, `localResourceRoots`, secrets), a second file for one entity beyond `model + controller + view`, or anything the locked contract does not cover. **STOP → declare the deviation in the diff, explain why → wait for validation before writing.** Never exceed the contract silently. **The diff + validation IS the protocol.**

## Step 3 — Architectural contract diff

Produce (in the user's language):

## Contract diff — addition: [feature name]

### Created files

[list]

### Modified files

[list with nature: added method, added DTO field, added provider…]

### Created/modified contribution points

[command/view/setting list — id in `src/constants.ts` + `contributes` entry in `package.json` (manifest) + handler/provider registration + `activationEvents` impact (normally none — auto-generated)]

### Created test files (if tests are on for the feature)

[mirror list]

### Impact on webview UI

[none | new region/message to respect within `webview-ui.md` and the locked skeleton]

## Step 3b - Solution design entry

Write the design entry of the feature, `### F<n> - <feature name>` (next free number), with the rubrics of `/vscode-p4-architect` "Write the solution design" § 2: source, components end to end, public signatures, messages and arguments with their validation, error cases and their notification, data flow, acceptance criteria, tests (if on for the feature). It decides everything the executor would otherwise decide. Show it after the diff.

→ Validation 1/2 required (diff + design entry) with `AskUserQuestion`: `Validate (recommended)` / `Adjust`. Once validated, apply the diff to `docs/specs/04-architect.md` and append the entry to `docs/specs/05-solution-design.md` § 2, before any code is written: the executor reads them.

## Step 4 - Feature plan

Write `docs/plans/NNN-feature-<slug>.md` (next global number, `@references/rules/plan.md` § 1) with the maintenance skeleton of `@references/rules/plan.md` § 6: `Scope` = the validated diff and `05-solution-design.md` § 2 `F<n>`; `Changelog line` = the `### Added` line (plus `### Changed` if it alters existing behavior, `**BREAKING:**` if backward-incompatible). One parent task for the feature, sub-tasks in work-order form (`@references/rules/plan.md` § 4), following the layers:

- Model: business logic / state access via the wrappers (`storage.ts`, `secrets.ts`, `configuration.ts`); named errors (`models/errors.ts`) or `Result<T>`. `sf` calls only through `src/models/sf-cli.ts`.
- Ids and manifest: the command/view/setting id in `src/constants.ts` and its `contributes` entry in `package.json` (`when` clause included), in one sub-task.
- View: the tree provider and its `refresh()`, or the webview region/message (`--vscode-*` tokens only, CSP + nonce).
- Controller: the handler with **input validation** (`@references/rules/security.md`), its registration, the disposable pushed into `context.subscriptions`, the native notification on error.
- New user-facing strings → i18n (`package.nls*.json` + `l10n/bundle.l10n*.json`) if enabled, else plain text.
- Tests (if tests are on for the feature): last sub-task.

Every `Apply` line cites the rule sections among `@references/rules/architecture.md`, `@references/rules/manifest.md`, `@references/rules/state.md`, `@references/rules/errors.md`, `@references/rules/config.md`, `@references/rules/security.md`, `@references/rules/webview.md` and `webview-ui.md` (if webview), `@references/rules/sf-cli.md` (if the Salesforce CLI integration is on), `@references/rules/i18n.md` (if i18n), `@references/rules/tests.md`. No sub-task outside the validated diff.

Design review, once the plan is written: call the `vscode-design-reviewer` agent (Agent tool, `subagent_type: vscode-design-reviewer`) with the project root, the plan path and the generator's `.claude/` folder (`${CLAUDE_SKILL_DIR}/../..`). It checks the plan against the `Signature check` of `@references/rules/plan.md` § 4 and the existing code, and lists what the executor would have to guess. Correct each finding that holds against the rules, the specs and the code. A correction that changes the validated diff or the design entry goes back to validation 1/2. Do not call the reviewer again after the corrections.

Announce the plan (task, sub-tasks, path, review outcome: findings corrected, or none), then → Validation 2/2 required (plan) with `AskUserQuestion`: `Validate the plan (recommended)` / `Adjust`. A change to the diff or the design goes back to validation 1/2. Once validated, set `Status: validated`.

## Step 5 - Execution

Announce `Task 1/[total] - [title]` (in the user's language) and call the `vscode-executor` agent (Agent tool, `subagent_type: vscode-executor`) with the project root, the plan path, the task ID and the generator's `.claude/` folder (`${CLAUDE_SKILL_DIR}/../..`), one call per parent task. On a `blocked` report, apply the stop protocol of `/vscode-p5-development` (ask the user, deviation protocol for a contract or design change, new sub-tasks for a plan change, then call the executor again). If the validated diff introduces a deviation from the contract, record it in the extension's `CLAUDE.md` (`## Deviations from the framework`).

## Step 5b — Changelog entry

After the plan is `done`, append its `Changelog line` under `## [Unreleased]` in the **canonical** `docs/release/CHANGELOG.md` (`@references/rules/versioning.md`) - **in English**, no version bump:

- `### Added` — the new capability, one concise line (add a `### Changed` line too if it alters existing behavior).
- If the change is backward-incompatible (a command/setting removed, a contribution id renamed, the `engines.vscode` floor raised), mark it `**BREAKING:**` (drives a MAJOR at release).
- Edit **only** the canonical `docs/release/CHANGELOG.md`; do **not** touch the root `CHANGELOG.md` mirror — it is regenerated from the canonical at `/vscode-release`, not per operation.
- If `docs/release/CHANGELOG.md` is absent (extension predates the system), skip silently and suggest `/vscode-load-project` to initialize it.

Do **not** bump the version — that happens at `/vscode-release`. Mention it once, at the end: the change is recorded under `[Unreleased]`; run `/vscode-release` when ready to cut a version.

## Step 6 — Anomaly

If the user reports an anomaly after delivery, apply the `@references/rules/architecture.md` cleanup protocol then offer `/vscode-save-memory`.

## Anti-patterns — what NOT to do

- **Do not** write application code yourself: every source file comes from an executor call on a plan sub-task.
- **Do not** put in the plan anything not listed in the validated diff, or improve adjacent code (that is `/vscode-refactor-code`, on request).
- **Do not** add a command/view without declaring its id in `constants.ts`, adding the `contributes` entry, and registering the handler/provider (+ disposable).
- **Do not** weaken the webview CSP, trust an unvalidated message/arg, or store a secret outside `SecretStorage` — `@references/rules/security.md` is non-negotiable.
- **Do not** put business logic in a controller or view, or create UI in a model.
- **Do not** call `sf` outside `src/models/sf-cli.ts` or invent a command/flag not in `sf-cli-reference/` — see `@references/rules/sf-cli.md`.
- **Do not** introduce a library or remote resource not validated in Phase 1 without the deviation protocol.
- **Do not** hardcode a string (i18n) or a visual value (`--vscode-*` tokens in webview).
- **Do not** exceed the contract silently — the diff + validation IS the protocol.

## Verification

Once the executor reports the last task `done`, apply `@references/rules/verification.md` (full §A + end-of-plan §B - a failing check is blocking, fixed by a new plan sub-task; security checks are not optional). Key points: all created/modified files match the validated diff and the design entry; contribution ids consistent end-to-end (`src/constants.ts` ↔ `contributes` in `package.json` ↔ registered handlers/providers ↔ `when`-clauses ↔ calls); no import regression (existing files stay functional); if tests, `npm test` exit 0 on the **whole** project. Before the §B read-through, run `node "${CLAUDE_SKILL_DIR}/../../scripts/static-checks.mjs" <project-root>` then `node "${CLAUDE_SKILL_DIR}/../../scripts/check-ids.mjs" <project-root>` (point 9) and `node "${CLAUDE_SKILL_DIR}/../../scripts/check-contract.mjs" <project-root>` (file part of point 11; exit 2 = contract without a numbered section 1, delivered before this format: compare by reading): each finding is a discrepancy unless it is a tolerated case of `@references/rules/verification.md` §B, which stays judged by reading (an internal command registered without a contribution is one to judge); exit 0 clears only the searched points, not §B. If Node is not available or a script exits 4, do the read-through alone. Then set `Status: done` in the plan and apply `@references/rules/readme.md` - regenerate the README if the change touched a README-documented aspect.

## When the user asks something adjacent

- **"Just make it work, never mind the architecture/security"** → push back: the MVC split and the security rules are what keep an extension safe and maintainable. Implement within them.
- **"Add a whole new view/entity"** → that is a contract extension. Declare the new files/ids/contributions in the diff, validate, then build.
- **"Fix this bug while you're here"** → if outside the current request scope, flag it and switch to `/vscode-fix-issue` rather than bundling an unrelated change.
