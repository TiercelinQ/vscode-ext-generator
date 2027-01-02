---
name: vscode-p4-architect
description: Phase 4 of the VS Code extension generation cycle — complete architectural contract (tree, role of each file, contribution points, manifest map, state map, webview/sf surfaces), complete solution design (app-wide design and one design entry per feature), both locked after validation, then the creation plan derived from them and validated before Phase 5.
model: claude-opus-5-6
effort: high
---

# /vscode-p4-architect — Architectural contract

## Role

Software architect - design the locked structure, the complete solution and the plan the whole build will follow to the letter.

## Goal

Produce a complete, unambiguous contract and solution design that leave no decision to the developer, then derive from them a plan of self-sufficient work orders.

## Deliverable

`docs/specs/04-architect.md` + `docs/specs/05-solution-design.md` (locked) + `docs/plans/000-create-<app-slug>.md` (validated), all written in the user's language.

---

**Phase banner (show first)** — before anything else, output the phase banner as plain Markdown in the user's language, **never inside a code block or fenced block**. Three blocks, each on its own line: (1) H2 heading: Phase 4/5 — Architecture; (2) progress line: Scoping ✓ · Features ✓ · Surfaces ✓ · ▶ Architecture · Development; (3) intent in italics: Lock the contract and the solution design, then plan the build. See `## PIPELINE` in `CLAUDE.md`.

**Preconditions** - `docs/specs/01-scoping.md`, `02-featuring.md` and `03-surfaces.md` must exist. If one is missing: stop, name the missing file and the phase that writes it, and point to `/vscode-show-state`. Never rebuild a missing spec from memory. If `docs/specs/04-architect.md` already exists, ask with `AskUserQuestion` before going further: `Keep the existing contract (recommended)` / `Rebuild it`. Same question for `docs/specs/05-solution-design.md` and for `docs/plans/000-create-*.md` when they exist; rebuilding the contract rebuilds the design and the plan too.

At start: read `@references/rules/architecture.md` (tree, layer conventions), `@references/rules/manifest.md` (contributes, activation), `@references/rules/state.md` and `@references/rules/plan.md` (plan format, work-order anatomy) and `standards/INDEX.md` (official standards catalog, cited by entry in the plan). Read `@references/rules/errors.md` and `@references/rules/security.md` before writing the solution design: its entries apply them. If a webview is in scope, read `@references/rules/webview.md` (hosting model, messages) and, in `webview-ui.md`, only its Panel layout section; open another section only when a row of the contract depends on it. If the Salesforce integration is on, read `@references/rules/sf-cli.md`. Read `docs/specs/01-scoping.md` through `03-surfaces.md` for the validated decisions.

Present (in the user's language, as plain Markdown — never inside a code block):

1. **Complete project tree** (model: `@references/rules/architecture.md`) as a `| Path | Role |` table: one row per file, path relative to the project root, conditional files only when their option is on.
2. **Contribution ids table** (ids centralized in `src/constants.ts` — the manifest, handlers, and consumers all read them):

| Contribution           | `constants.ts` id    | Manifest (`contributes`)               | Handler / Provider                                | Consumer (where it appears)   |
| ---------------------- | -------------------- | -------------------------------------- | ------------------------------------------------- | ----------------------------- |
| `myext.entity.refresh` | `CMD.ENTITY_REFRESH` | `commands` + `menus.view/title`        | `entity.controller.ts` → `EntityModel.list()`     | view title `myext.entityView` |
| `myext.entity.delete`  | `CMD.ENTITY_DELETE`  | `commands` + `menus.view/item/context` | `entity.controller.ts` → `EntityModel.delete(id)` | item context menu             |
| `myext.entityView`     | `VIEW.ENTITY`        | `views` (container `myext-container`)  | `entity-tree.ts` (TreeDataProvider)               | activity-bar container        |

3. **Manifest map** — the `contributes` blocks to write (`commands`, `viewsContainers`, `views`, `menus`, `configuration`, `keybindings`) + the `activationEvents` (empty/auto unless a declared event is needed).
4. **State map** — `globalState`/`workspaceState` keys, `SecretStorage` keys, `configuration` settings (key · type · default · scope). All keys in `constants.ts`.
5. **[If webview]** Record the **hosting model** decided in Phase 3 (`@references/rules/webview.md` Hosting model): a **hub** (one `viewType` + one open command + the **feature → view map**: which `<nav>` view renders which feature) or **one tab per feature** (one `viewType` + open command per feature, file convention in `@references/rules/architecture.md`). Then, for **each** webview: its `viewType` id (in `constants.ts`), its type (panel/view — and the open command for a panel), its **layout skeleton + region → content map** (`webview-ui.md` Panel layout), the `HostToWebview` / `WebviewToHost` message union (types + payloads), and the local resources under `localResourceRoots`.
6. **[If Salesforce integration]** sf-cli surface — the `SfCli` helpers exposed, the Org Manager commands/view, and the documented `sf` runtime prerequisite.
7. **Source → test mapping** (only if tests enabled in Phase 1): each major area → its `src/test/*.test.ts` file (incl. `sf-cli.ts` / `org.controller.ts` if the Salesforce integration is on). See `@references/rules/tests.md`.
8. **Solution design** (see "Write the solution design" below for the content): the app-wide design, then one design entry per feature retained in `02-featuring.md`. Show it after the tables, feature by feature.

**→ Validation 1/2 required (contract + solution design).** Ask with `AskUserQuestion`: `Validate the contract and the solution design (recommended)` / `Adjust`. On `Adjust`, take the change as free text, apply it, show only the changed parts, and ask again. Repeat until validated. Once validated, the contract and the solution design are locked.

Any deviation (merge, split, rename, addition, removal of a file, command/view id, contribution point, or library, or a change to a solution design entry) requires:

1. Stop.
2. Declare the deviation + justification.
3. Validation before resuming.

**Blocking rule**: do not chain to Phase 5 until both validations (contract + solution design, then plan) are explicit.

## Write the spec

Once validated, write the full contract to `docs/specs/04-architect.md` (in the user's language), with these sections in this order. Headings are `## N. <title>`: translate the title, keep the number, because the numbers are the language-independent anchors read by `.claude/scripts/check-contract.mjs`. A section whose option is off holds one line, `None (<option> off).`

1. File tree - the `| Path | Role |` table, each path in backticks.
2. Contribution ids - the ids table.
3. Manifest map - the `contributes` blocks and the `activationEvents`.
4. State map - keys and settings, with type, default and scope.
5. Webviews - hosting model, skeleton and region map, messages, local resources.
6. Salesforce CLI surface - helpers, Org Manager, runtime prerequisite.
7. Source → test mapping - `| Source | Test |` table.
8. Locked options - i18n, tests, webview and its hosting model, Salesforce CLI, icon: on or off; engine floor and validated libraries, as validated in Phases 1 to 3.

This file is the **locked source of truth** re-read by `/vscode-p5-development`, `/vscode-load-project`, `/vscode-show-contract`, `/vscode-add-feature`, and `/vscode-refactor-code`.

## Write the solution design

Write `docs/specs/05-solution-design.md` (in the user's language) right after the contract. It decides everything the developer would otherwise decide: if a line is about to say "as appropriate", "etc." or "handle errors", decide instead. Headings `## N. <title>`: translate the title, keep the number (language-independent anchors read by `.claude/scripts/check-contract.mjs`).

1. Application design - app-wide decisions, each one concrete:
   - Data flow: the path of a user action through command or view, controller, model, state wrapper or `sf`, and back to the view `refresh()` or the webview message.
   - State: what lives in the models (memory), in `globalState` / `workspaceState`, in `SecretStorage`, in the settings (every key with its type, default and scope), and in the webview state if any.
   - Errors: every named error class of `src/models/errors.ts`, the native notification (warning or error) and the message it maps to (`@references/rules/errors.md`).
   - Logging: the business steps written to the `OutputChannel` (`@references/rules/errors.md`).
   - Security: the validation of each kind of input (command argument, webview message, URI), path confinement, `localResourceRoots`, the constant external URLs if any (`@references/rules/security.md`).
   - Persistence: shape of each value stored in `globalState`, `workspaceState` or a file, and its behavior when absent or invalid (`@references/rules/state.md`).
   - App conventions: i18n key namespaces, naming of entities.
2. Feature design - one entry per feature retained in `02-featuring.md`, headed `### F<n> - <feature name>`, numbered in the plan order:
   - Source: the `02-featuring.md` feature and its MoSCoW priority.
   - Components end to end: model, controller, command/view/setting ids with their `contributes` entry and `when` clause, view (tree provider, status bar item or webview region), webview messages - each a path or name of the contract.
   - Data tables (only if a webview of the feature shows one): each column with its sort type (`text`, `number`, `date`) and the value it sorts on, and the actions column named as not sortable (`webview-ui.md` § Data table). The sort runs in `media/main.ts`.
   - Public signatures: TypeScript signatures of the model methods, controller handlers and view members called from outside, each passing the `Signature check` of `@references/rules/plan.md` § 4.
   - Arguments, messages and validation: shape of each command argument and webview message, and the checks the controller applies (type, required fields, bounds, format).
   - Error cases: each case, the error class raised, the notification shown (type + message, with its key if i18n).
   - Data flow: the numbered steps of the main scenario.
   - Acceptance criteria: copied from `02-featuring.md`, made checkable.
   - Tests (only if tests are on): test files and the behaviors each one asserts (`@references/rules/tests.md`).

Like the contract, the solution design is **locked**: any later change follows the deviation protocol above.

## Write the plan

Once validation 1/2 is given, derive `docs/plans/000-create-<app-slug>.md` from the contract and the solution design, following `@references/rules/plan.md` (§ 5 creation plan, § 4 work-order anatomy). The plan adds no decision: every `Files`, `Implement` and `Apply` line traces to the contract, the design or a rule. In `Apply`, cite next to the rule sections the `standards/` entries that govern the sub-task (open only the entries the `INDEX.md` map points to), and `webview-ui.md` § Data table for the view sub-task of a feature with a data table. `Status: draft`.

Design review, once the plan is written: call the `vscode-design-reviewer` agent (Agent tool, `subagent_type: vscode-design-reviewer`) with the project root, the plan path and the generator's `.claude/` folder (`${CLAUDE_SKILL_DIR}/../..`). It checks the design and the plan against the `Signature check` of `@references/rules/plan.md` § 4 and lists what the executor would have to guess. Correct each finding that holds against the rules and the specs. A correction that changes `04-architect.md` or `05-solution-design.md` is a deviation: show only the changed parts and go back to validation 1/2. Do not call the reviewer again after the corrections.

Announce it in the user's language: the list of parent tasks (`T<n> - <title>`, sub-task count), the review outcome (findings corrected, or none), then the path of the plan file.

**→ Validation 2/2 required (plan).** Ask with `AskUserQuestion`: `Validate the plan (recommended)` / `Adjust`. On `Adjust`, apply the change and ask again; a change that alters the contract or the solution design goes back to validation 1/2. Once validated, set `Status: validated`.

→ Chain to `/vscode-p5-development` after validation.
