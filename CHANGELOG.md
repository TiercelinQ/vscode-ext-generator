# Changelog

All notable changes to this generator are documented in this file.
The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.
(This is the changelog of the **generator** itself, distinct from the `docs/release/CHANGELOG.md` / root `CHANGELOG.md` of each generated extension.)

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
