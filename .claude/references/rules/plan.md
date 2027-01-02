# Plan rules - VS Code extension

> Single source of truth for every plan of a generated extension: naming, format, work-order anatomy, ticking, stop conditions and resume. Referenced by `/vscode-p4-architect`, `/vscode-p5-development`, the `vscode-executor` agent, `/vscode-add-feature`, `/vscode-fix-issue`, `/vscode-refactor-code`, `/vscode-load-project`, `/vscode-show-state`, `/vscode-save-session` and `/vscode-app` - never duplicated in them.
> Principle: the architect decides everything, the executor decides nothing. A plan carries no decision of its own: every line traces to the contract (`docs/specs/04-architect.md`), the solution design (`docs/specs/05-solution-design.md`) or a rule.

---

## 1. Location and naming

- Every plan lives in `docs/plans/` at the project root, one file per plan, named `NNN-<type>-<slug>.md`.
- `NNN`: global sequence on 3 digits, all types together. Next number = highest `NNN` found in `docs/plans/*.md` + 1. The file order is the history of the extension.
- `<type>`: fixed English token, never translated - `create`, `feature`, `fix`, `refactor`.
- `<slug>`: kebab-case ASCII, no accents, from the plan title (e.g. `export-csv`).
- `000` is reserved for the creation plan, unique per extension: `000-create-<app-slug>.md`, `<app-slug>` = the extension name in kebab-case. It is frozen once every box is ticked; only an explicit user request starts a new creation cycle.
- The status lives in the plan header, never in the file name: S0, the changelog and the solution design link to plans by name.
- `docs/plans/` is covered by the `docs/*` rule of `.gitignore` (`@references/rules/config.md` § `.gitignore`), like the specs. Do not add a negation for it.

## 2. Roles

- **Architect** (Opus) writes the plan: `/vscode-p4-architect` for `000-create`, `/vscode-add-feature`, `/vscode-fix-issue` and `/vscode-refactor-code` for maintenance plans. The user validates the plan (`AskUserQuestion`) before any execution.
- **Executor**: the `vscode-executor` agent (`.claude/agents/vscode-executor.md`, Sonnet) runs **one parent task per call**, in a fresh context. It never talks to the user.
- **Caller**: the skill that owns the plan (p5 for `000-create`, the maintenance skill otherwise). Before each call it announces `Task N/[total] - [title]` (in the user's language), then calls the executor with the project root, the plan path, the task ID and the generator's `.claude/` folder (`${CLAUDE_SKILL_DIR}/../..`, where the rules live), reads the report, and chains to the next task without pause. On a stop it asks the user, applies the answer (section 8) and calls the executor again.

## 3. Plan format

The body is written in the user's language. Header keys, status values, section anchors `T<n>` and the `Blocked` heading stay in English: they are read by the skills whatever the language.

```markdown
# Plan NNN - <title>

Type: create | feature | fix | refactor
Status: draft | validated | in-progress | blocked | done
Sources: docs/specs/04-architect.md · docs/specs/05-solution-design.md [§2 F<n> for a feature plan]
Current task: T<n>.<m>
Updated: YYYY-MM-DD

## T1 - <title>

- [ ] T1.1 <sub-task title>
  - Files: `<path>`, `<path>`
  - Implement: <what, with the signatures copied from the design>
  - Apply: `@references/rules/<file>.md` § <heading>, ...
  - Done when: `verification.md` §B items <n>, <n>; <specific check if any>

## Blocked

(empty while nothing blocks; otherwise: sub-task, command output quoted, cause, attempts made, question for the user)
```

Status changes: `draft` → `validated` (user validation) → `in-progress` (first tick) → `done` (last box ticked and the verification of the plan passed). `blocked` is set by the executor on a stop and reset to `in-progress` by the caller once the user has answered.

## 4. Work-order anatomy (sub-task)

Each sub-task is a self-sufficient work order. The executor reads it, the design entry it points to and the rule sections it cites, and nothing else is needed.

- **Files**: exact paths, each present in the contract tree (`04-architect.md` § 1). A file absent from the contract is a contract deviation, decided by the architect before the plan is validated, never by the executor.
- **Implement**: what to write, precise enough to leave no choice: public signatures, command, view and configuration ids, webview message shapes and their validation, error cases and the native notification each one raises, copied or referenced from `05-solution-design.md` (§ 1 for extension-wide design, § 2 `F<n>` for a feature). Forbidden wording: "as needed", "etc.", "handle errors" without naming them, "choose a suitable...".
- **Apply**: the rule sections that govern this change, cited by file and heading (e.g. `@references/rules/errors.md` § Rules, `@references/rules/security.md` § 2. Untrusted input validation). When an official standard governs the change, `Apply` also cites its entry, `standards/<file>.md` § `<ID>` (catalog: `standards/INDEX.md`); the rule wins over the entry. A webview change also cites the `webview-ui.md` sections it follows (e.g. `webview-ui.md` § Data table for a webview with a data table). The executor loads only these sections and entries, by heading with `scripts/read-section.mjs`, plus the always-on reminders of section 5.
- **Done when**: the `verification.md` §B items to read through for this sub-task, plus any specific check (e.g. "command declared in `constants.ts`, contributed in `package.json` and registered").
- Size: one coherent change, usually 1 to 3 files. A sub-task never spans two features.
- **Signature check**: the executor may not change a signature, so one the tooling refuses stops the task. Before the plan is validated, every signature in `05-solution-design.md` and in the `Implement` lines passes these checks:
  - no `any`, explicit or implied (TypeScript strict);
  - no reserved word of strict mode as a name (`arguments`, `eval`, `implements`, `interface`, `let`, `package`, `private`, `protected`, `public`, `static`, `yield`);
  - every class the plan creates has its constructor written out (parameters and types), the extension core of T2 included: the executor never defines one;
  - every public signature typed (parameters and return); the argument of a command handler and an incoming webview message are typed `unknown` and validated (`@references/rules/security.md` § 2);
  - a class that implements a `vscode` interface (`TreeDataProvider`, `WebviewViewProvider`) gives its methods the return types of that interface, and uses no API newer than the `engines.vscode` floor.

## 5. Creation plan (`000-create-<app-slug>.md`)

Derived by `/vscode-p4-architect` from the validated contract and solution design. Task order:

1. **T1 - Foundations**: `package.json` (identity, `engines.vscode` floor and the matching exact `@types/vscode`, `main`, every dependency of the contract, the scripts of `@references/rules/config.md` § `package.json`, an empty `contributes`), `esbuild.js` (`@references/rules/config.md` § esbuild, second entry for `media/main.ts` if webview), `tsconfig.json`, `eslint.config.mjs`, `.prettierrc`, `.vscode/launch.json` and `.vscode/tasks.json` (`@references/rules/config.md` § `.vscode/`), `.gitignore` (`@references/rules/config.md` § `.gitignore`), `.vscodeignore` (`@references/rules/manifest.md` § `.vscodeignore`), `LICENSE`, `.vscode-test.mjs` and the `pretest` script if tests (`@references/rules/tests.md`), extension icon copied to `resources/icon.png` if a `.png` path is recorded in `01-scoping.md` (shell copy `Copy-Item -LiteralPath <path> -Destination resources/icon.png`, never `Write`: binary file; not found = default icon, noted for the README), then `npm install`. No source file yet: T1 is done when `npm install` exits 0.
2. **T2 - Extension core**: `src/constants.ts`, `src/types.ts` (`Result<T>`, webview message union if webview), `src/models/errors.ts`, the state wrappers the contract keeps (`storage.ts`, `secrets.ts`, `configuration.ts`, `@references/rules/state.md`), `src/controllers/index.ts` (`registerAll`), `src/extension.ts` with the strict order of `@references/rules/architecture.md` § `activate()` sequence, the `viewsContainers` and `configuration` blocks of the manifest, `package.nls*.json` and `l10n/` if i18n, the hub shell if the hosting model is a hub (`src/views/webview/html.ts`, `media/main.css`, `media/main.ts`, `webview-ui.md` § Panel layout), then, if tests are on, `src/test/global.d.ts`, the activation test and the tests of these files (`@references/rules/tests.md`, mapping of `04-architect.md` § 7). After T2 the extension activates without error and contributes nothing but its containers.
3. **Option task** when on: Salesforce CLI (`src/models/sf-cli.ts`, `src/controllers/org.controller.ts`, `src/views/orgs-tree.ts`, ids, `contributes` blocks and registration of the Org Manager, `@references/rules/sf-cli.md`). It ends with the tests of its files if tests are on (`@references/rules/tests.md`, mapping of `04-architect.md` § 7).
4. **One task per feature** of `05-solution-design.md` § 2, end to end, in dependency order, Must before Should before Could. Sub-tasks follow the layers: model, then ids in `constants.ts` + `contributes` blocks of `package.json` + i18n keys, then view (tree provider, status bar or webview with its CSS and script), then controller + registration in `registerAll` and `extension.ts`, then tests of the feature if tests are on (`@references/rules/tests.md`, mapping of `04-architect.md` § 7). A feature task adds to the shared files (`constants.ts`, `types.ts`, `package.json`, `extension.ts`) without rewriting what an earlier task delivered.

Each parent task from T2 on leaves the project compilable: `npm run typecheck` and `npm run lint` pass at its end (quick verification, `@references/rules/verification.md` §A). The delivery files (README, generated `CLAUDE.md`, `docs/release/CHANGELOG.md` and its root mirror, `.claude/settings.json`, S0) and the `.vsix` (`npm run package` needs the README, the `LICENSE` and the root changelog) are produced by `/vscode-p5-development` after the last task, outside the plan.

Always-on reminders the executor applies to every sub-task, without citation: TypeScript strict, no `any` without justification, TSDoc on classes and public API, no `// TODO` or placeholder, every disposable pushed into `context.subscriptions`, no id string outside `src/constants.ts`, no hardcoded color or size in a webview, no library outside the contract.

## 6. Maintenance plans (`feature`, `fix`, `refactor`)

Written by the maintenance skill after its design step, validated by the user, executed by the same executor. Skeleton:

```markdown
# Plan NNN - <title>

Type: feature | fix | refactor
Status: draft
Sources: docs/specs/04-architect.md · docs/specs/05-solution-design.md [§2 F<n>]
Current task: T1.1
Updated: YYYY-MM-DD

## Request and assumptions
## Scope
## T1 - <title>
## Verification
## Changelog line
## Blocked
```

- **Scope**: `feature` = the validated contract diff and the new design entry `05-solution-design.md` § 2 `F<n>`; `fix` = symptom and root cause; `refactor` = findings and the promise that behavior does not change.
- **Changelog line**: the `[Unreleased]` category and the line the caller adds to `docs/release/CHANGELOG.md` (`@references/rules/versioning.md`).
- **Reduced skeleton** for a very small fix (one file, no contract or design change): header, then four lines `Symptom`, `Cause`, `Fix`, `Verification`, one sub-task `T1.1`, and `## Blocked`.

## 7. Ticking

- The executor ticks a sub-task (`- [ ]` → `- [x]`) right after its work is written and its `Done when` checks pass, then updates `Current task` and `Updated`.
- A parent task is done when all its sub-tasks are ticked and the quick verification passes (from T2 on for the creation plan).
- Never untick a box and never rewrite an `Implement` line. A plan change goes back to the architect: the caller proposes it, the user validates it, and it is written as new sub-tasks.
- No copy of the boxes anywhere else (S0, sessions): they point to the plan.

## 8. Stop conditions and resume

The caller chains tasks without pause. The executor stops, writes the `Blocked` section, sets `Status: blocked` and returns, only on:

1. a persistent failure after 2 attempts at fixing the root cause on the same sub-task (command output quoted);
2. a needed deviation from the contract or the solution design;
3. a business assumption the plan, the design and the specs do not answer - missing information is never filled by a guess;
4. a missing environment (Node, npm, network for `npm install`).

The caller asks the user with `AskUserQuestion`, applies the answer (a contract or design change follows the deviation protocol of `/vscode-p4-architect`, then the architect amends the plan), resets `Status: in-progress`, clears `Blocked`, and calls the executor again.

Resume: a plan with status `in-progress` or `blocked` restarts at its first unticked sub-task. The caller announces `Resuming at T<n>.<m> - <title>` and never redoes a ticked sub-task.

## Integrity verification

Detailed in `@references/rules/verification.md`. Key points: the plan exists in `docs/plans/` under the naming of section 1, its status is `done` at delivery, and every delivered file traces to a ticked sub-task.
