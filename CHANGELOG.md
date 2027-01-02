# Changelog

All notable changes to this generator are documented in this file.
The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.
(This is the changelog of the **generator** itself, distinct from the `docs/release/CHANGELOG.md` / root `CHANGELOG.md` of each generated extension.)

## [3.0.0] - 2027-01-02
### Added
- `.claude/references/rules/plan.md`: single source of every plan of a generated extension. Plans live in `docs/plans/` as `NNN-<type>-<slug>.md` (`create`, `feature`, `fix`, `refactor`; `000` reserved for the creation plan), each sub-task a self-sufficient work order, with ticking, stop conditions and resume. Its "Signature check" lists the signatures the tooling would refuse.
- `.claude/agents/vscode-executor.md`: Sonnet sub-agent that executes one parent task of a validated plan to the letter and stops on a missing decision. `.claude/agents/vscode-design-reviewer.md`: read-only Sonnet agent called once before a plan is validated (Phase 4, `vscode-add-feature`, `vscode-fix-issue`, `vscode-refactor-code`).
- `vscode-p4-architect` writes `docs/specs/05-solution-design.md` (app-wide design and one entry per feature) and the creation plan, with two blocking validations: contract and solution design, then plan.
- `.claude/scripts/`: `read-section.mjs` (only the requested sections of a Markdown file), `outline.mjs` (public outline of the code, without bodies), `check-contract.mjs` (files of the contract present, sections of the specs) and `write-delivery-files.mjs` (delivered `.claude/` files, from `.claude/templates/delivery/`).
- `.claude/standards/`: catalog of official standards, `INDEX.md` plus `extension-api.md` (28 entries), `webview.md` (15), `typescript.md` (13) and `node.md` (10). Each entry quotes its official source page and a check date; the rules win. Plan sub-tasks may cite an entry in `Apply`.
- `references/rules/plan.md` § 5 and `tests.md`: the tests of the extension core (T2) and of the Salesforce CLI option are planned in their own task.

### Changed
- **BREAKING:** batches and calibration are removed (`## CALIBRATION`, the batch tables of `rules/architecture.md`, the tests batch, `Batch N/[total]`). The creation plan runs T1 foundations (`package.json`, esbuild, tsconfig, ESLint, `npm install`), T2 core, then option tasks and one task per feature end to end, each with its tests.
- **BREAKING:** the rules move from `.claude/rules/` to `.claude/references/rules/`. Claude Code loads `.claude/rules/` at session start; they are now read on demand.
- `vscode-p5-development` runs the creation plan through the executor, one call per parent task, without pause. Session S0 is living: created at the start of Phase 5, rewritten at each new element and each stop, frozen at delivery.
- `vscode-add-feature` (now on Opus) designs only, then the executor writes the code; `vscode-fix-issue` and `vscode-refactor-code` write a plan and delegate. `vscode-load-project`, `vscode-show-state`, `vscode-save-session` and `vscode-app` read `docs/plans/`.
- `verification.md` classifies the commands as quick (typecheck and lint) or full, with their cadence inside a plan.
- The existing scripts are called by the commands they replace (`vscode-run-tests`, `vscode-release`, `vscode-p5-development`, `vscode-add-feature`, `vscode-fix-issue`), with the manual procedure as a fallback when Node is absent.
- Phases 1 to 5: an existing spec is never overwritten without a confirmation, a missing spec stops the phase, and the questions are grouped with the recommended option first.
- Skills and agents run on `claude-opus-5-6` and `claude-sonnet-5-6`. Each Sonnet skill gets a "Questions and replies" section (ask only what the skill calls for, choose a sensible option for the rest and say so; short confirmations are a default, not a limit), and `vscode-load-project`, `vscode-generate-readme` and the two agents may write full sentences where one line is not enough. `vscode-trace-feature` moves to Opus.
- Data tables of a webview: every data column is sortable, only the actions column is excluded (`webview-ui.md`, `verification.md` §B.12); `vscode-p4-architect` records the sort type of each column.

### Fixed
- `sf` runner (`references/rules/sf-cli.md`): a value that contains a line break or a null character is refused, and the SOQL helpers replace line breaks with spaces. `cmd.exe` stopped at the line break and the rest of the command, `--json` included, was lost.
- `sf` runner: each output stream is decoded as one UTF-8 stream: an accented character cut between two chunks of a long answer is no longer damaged. `sf` is found in a PATH entry written between quotes.
- `bump-release.mjs` lists (and writes) a file only when its version line really changed, and names the files where no version line was found.
- `GUIDE.md`: the model table matches the skills.
- `vscode-run-tests`: the suite is described as delivered by the tests sub-task of each task, not only of the feature tasks.

### Security
- `sf` runner: on Windows, `sf` is resolved to an absolute path found in PATH only, and the child process gets `NoDefaultCurrentDirectoryInExePath=1` and a PATH without empty or relative entries. A `sf.cmd` or `node.cmd` planted in the current directory is no longer run.
- The `<ext>.sfPath` setting has the `machine` scope: a workspace can no longer choose the program that is run.

Not run: an extension generated end to end with this version.

## [2.0.2] - 2026-12-28
### Changed
- Delivered `.claude/settings.json` (`vscode-p5-development`): `Bash(npm:*)`, `Bash(npx:*)` and `Bash(node:*)` are replaced by the checks the maintenance skills run: `npm run lint`, `npm run typecheck`, `npm run build` and `npm test`. In a delivered extension, `npm install`, `npm run package` and every direct `npx` or `node` command now ask for confirmation.

## [2.0.1] - 2026-12-06
### Security
- `sf` runner (`rules/sf-cli.md`): `run()` refuses any argument that contains `"`. On Windows `cross-spawn` runs the `sf.cmd` shim through `cmd.exe` and doubles the escaping only for a shim under `node_modules/.bin`: through the global npm shim, an argument with an odd number of `"` followed by `&`, `|`, `<` or `>` ran a command (checked on cross-spawn 7.0.6). The statements that cross-spawn never uses a shell are corrected in `rules/sf-cli.md`, `rules/security.md` and `rules/verification.md`.

## [2.0.0] - 2026-11-22
### Added
- `.claude/scripts/` with five dependency-free Node scripts: `bump-release.mjs` (also regenerates the root `CHANGELOG.md` mirror), `check-ids.mjs` (`constants.ts`, `contributes`, handlers and `when` clauses), `run-verification.mjs`, `static-checks.mjs` and `search-sf-catalog.mjs`. Tested on fixtures only, not on a generated project. The commands that could call them are unchanged.

### Changed
- **Major version.** Every skill now carries an `effort` field and a rebalanced `model` (`opus` for `p2-featuring`, `p3-surfaces`, `p4-architect`, `fix-issue` and `refactor-code`, `haiku` for `release` and `run-tests`), which changes the cost profile of every command. Values come from the 2026-11-22 cost and quality audit and the Claude Code skill frontmatter documentation.
- `vscode-show-state` names its sources (the latest `docs/sessions/SESSION_*_S*.md`, then the canonical changelog `docs/release/CHANGELOG.md`) instead of risking an invented state.
- `vscode-p5-development` loads `@rules/readme.md` and writes the delivered `README.md` in English (it is also the Marketplace page); `vscode-fix-issue` checks that `sf-cli.ts` uses `cross-spawn` with an args array.
- `vscode-save-memory` asks the memory category with `AskUserQuestion` instead of a typed A-D choice.
- `vscode-app` maintenance menu routes `/vscode-generate-readme`.
- `rules/verification.md` lists the skills that load it (all 7 of them, not 4).

## [1.5.0] - 2026-08-01
### Added
- Phase 5 offers `/vscode-save-session` between batches when the session is running long or the context is heavily loaded (safety net before saturation; automatic chaining stays the default).
- Phase 2 Step 1 separates `displayName` (may keep spaces — the Marketplace display name) from the space-free technical identifier (`name`, session filename), with normalization of a free-typed name.
- `/vscode-release` now updates the README title line (`# [APP_NAME] — v[NEW]`) as a targeted edit of that single line; the version-bump trigger is documented in `rules/readme.md`.
- The extension-template `.claude/settings.json` deny anchoring is documented as deliberate in Phase 5 ("Deny anchoring" note — no deny may match `docs/release/CHANGELOG.md`).

### Changed
- The CALIBRATION closing paragraph is harmonized across the 5 generators ("add files and push the size up", no dedicated batch).

### Fixed
- The Phase 5 batch-split line says "frozen in Phase 2" (was "Phase 1"), matching the canonical calibration freeze.

## [1.4.0] - 2026-07-26
### Added
- Phase 5 now writes the delivery baseline session file `docs/sessions/SESSION_<Ext>_S0.md` automatically at the end of the last batch (`/vscode-save-session` template, `N = 0`, overwritten if Phase 5 is replayed). Manual `/vscode-save-session` saves keep numbering from `S1`. The delivery summary links it; `.vscodeignore` already keeps `docs/**` out of the `.vsix`.

## [1.3.0] - 2026-07-25
### Added
- Generated extensions now ship a root `.gitignore` template (socle + VS Code build additions `node_modules/`, `/out/`, `/dist/`, `*.vsix`): new `## .gitignore` section in `rules/config.md`, wired into the `rules/architecture.md` tree and batch tables, the `p5-development` last-batch deliverables, and `rules/verification.md` (new cross-file check). Keeps `.vscode/` (F5 launch/tasks) and the root `CHANGELOG.md` mirror committed; kept distinct from `.vscodeignore`.
- README language requirement made explicit: the generated `README.md` is always English (public-facing Marketplace document, alongside the changelog) — new `## Language — English` section in `rules/readme.md` + the write step in `vscode-generate-readme`.

### Changed
- `rules/versioning.md`: corrected the language note now that the README is English (Specs stay in the user's language; the README and the changelog are English).

## [1.2.0] - 2026-07-18
### Added
- Webview data tables: columns are sortable ascending and descending (`<th>` click, `aria-sort`, codicon chevron indicator).
- Post-delivery reminder: the Phase 5 delivery summary and the generated extension `CLAUDE.md` now list the maintenance commands and `/vscode-release`.

### Changed
- Webview nav/aside labels word-wrap within the column instead of truncating.
- Phase 1 Salesforce CLI question is shown only when the objective mentions Salesforce (otherwise off, still enabled on explicit request).

## [1.1.0] - 2026-07-17
### Added
- App changelog + SemVer versioning system for generated extensions: new `rules/versioning.md`, new `/vscode-release` skill, a canonical `docs/release/CHANGELOG.md` (Keep a Changelog, English) plus its derived root `CHANGELOG.md` mirror required by vsce/marketplace and shipped in the `.vsix`.
- Maintenance skills (`add-feature`, `fix-issue`, `refactor-code`) now record their change under `## [Unreleased]` in the canonical changelog; `/vscode-load-project` offers to initialize the changelog retroactively on a legacy extension (seeding the canonical from the existing root `CHANGELOG.md`).

### Changed
- `CLAUDE.md`, `p5-development`, `verification.md`, `manifest.md`, `architecture.md`, `vscode-app`, `show-state` updated for the versioning system and the canonical/root-mirror split.

## [1.0.0]
- Unified edition baseline: 5-phase generation pipeline (p1 scoping to p5 development), calibration, MVC contract (`src/models/` · `src/controllers/` · `src/views/` · `src/extension.ts`), error contract (`Result<T>`, native notifications + `OutputChannel`), VS Code security lock (webview CSP + nonce, `SecretStorage`, `spawn` args array), native surfaces + optional webview (`--vscode-*` tokens), Salesforce `sf` v2 integration, and the maintenance skill set.
