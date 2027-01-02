---
name: vscode-load-project
description: Load an existing VS Code extension project (Phase 5 complete) from its specs and README — bring the generator rules to bear on already-delivered code. Invoke from the target project root.
model: claude-sonnet-5-6
effort: low
---

# /vscode-load-project — Load an existing project

## Role

Onboarding analyst — take charge of a delivered codebase under the generator rules.

## Goal

Understand the project's structure and confirm the rules apply to any later change.

## Deliverable

A confirmation block (in the user's language) of the loaded project, followed by what the user must know before a change.

## Questions and replies

- Ask only the questions and validations that this skill, or a rule it applies, calls for. For any other unclear detail, choose the most sensible option, keep going and say what you chose: here this wins over the "ask if uncertain" lines of `CLAUDE.md` (REASONING). Otherwise, stop to ask only before a step that is risky or hard to undo and that the user has not approved.
- The short confirmations and the lists asked for in `CLAUDE.md` (COMMUNICATION) are a default, not a limit: use full sentences to explain a choice, a risk, a failure or what a question changes.

---

Prerequisite: invoked from the target project root, `.claude/` present.

> If the project root has not been provided in this flow, first ask: `Project root to load? (folder path)`. Read everything below relative to that root.

1. **Read the source of truth in priority order:**
   - `docs/specs/04-architect.md` (locked contract - most reliable). If present, it is authoritative for the structure and the contribution points. `docs/specs/05-solution-design.md` (locked with it) is authoritative for the behavior of each feature.
   - Other `docs/specs/*` for the scoping/analysis/surfaces decisions.
   - `README.md` at the root. If both specs and README are absent: offer `/vscode-generate-readme` and stop.
1b. **Read the plans**: list `docs/plans/*.md` and read each header (`Type`, `Status`, `Current task`). Report every plan `in-progress` or `blocked` (with its `Blocked` section) and propose to resume it with the skill that owns its type (`create` → `/vscode-p5-development`, `feature` → `/vscode-add-feature`, `fix` → `/vscode-fix-issue`, `refactor` → `/vscode-refactor-code`). Absent folder: an extension delivered before plans existed, nothing to report.
2. **Detect tests** via `Glob` with the pattern `src/test/**/*.test.ts` → count the files for the Tests line.
3. Read `package.json` (the manifest: `engines`, `contributes`, `activationEvents`, `main`, scripts) + walk `src/` to confirm the structure (constants / types / models / controllers / views).
4. Confirm take-over with this block (in the user's language). Its labels and their order are fixed. Leave out a line that does not apply to this project, and write below the block, in sentences, what the user must know before a change (deviation, blocked plan, file that could not be read):

Project loaded: [APP_NAME] v[VERSION]

Stack : VS Code extension · TypeScript · esbuild
Contributions: [N commands · M views · settings/keybindings]
Entities detected: [list]
Webview: [hub | per-feature | none]
Tests : [present ([N] files) | absent]
Salesforce CLI: [enabled (sf v2 runner) | disabled]
Changelog: [present (top vX.Y.Z, [N] unreleased entries) | absent (init offered)]
Specs: [docs/specs present: yes/no]
Plans: [N plans, [list of in-progress / blocked: NNN-<type>-<slug> (T<n>.<m>)] | none]

Generator rules applied. Ready for: development · fixes · improvements · adjustments.

4b. **Changelog / versioning check (retroactive init).** Look for the canonical `docs/release/CHANGELOG.md`. If **present**, read the top released version and count the `## [Unreleased]` entries for the confirmation block. If **absent** (extension predates the versioning system), propose **once**, right after the confirmation block: initialize it with a seed following `@references/rules/versioning.md`. Read the current version from `package.json` `"version"`. Create the canonical `docs/release/CHANGELOG.md` (create `docs/release/`) with the Keep a Changelog preamble, an empty `## [Unreleased]`, and a `## [<current-version>] - <YYYY-MM-DD>` block. **If a root `CHANGELOG.md` already exists** (common — vsce/marketplace require it), seed the canonical **from it**: carry its released blocks into `docs/release/CHANGELOG.md` (add the `[Unreleased]` section above them); if it has no meaningful history, note the baseline (`### Added` / `- Baseline (changelog started).`). Leave the root `CHANGELOG.md` as the derived mirror (do not add `[Unreleased]` to it). Proposed, not imposed; if the user declines, do not re-propose (only on explicit request).

5. Read and apply all rules (`CLAUDE.md`, `@references/rules/plan.md` · `@references/rules/architecture.md` · `@references/rules/manifest.md` · `@references/rules/state.md` · `@references/rules/errors.md` · `@references/rules/security.md` · `@references/rules/config.md` · `@references/rules/versioning.md` · `@references/rules/verification.md`, + `@references/rules/webview.md`/`webview-ui.md` if webview, `@references/rules/sf-cli.md` if sf, `@references/rules/tests.md` if tests present) to any later change. The `@references/rules/*` are not auto-imported: read them before any code change.
6. Any structural or security deviation detected between the code and the rules (or vs `docs/specs/04-architect.md`): report it, do not fix without a request (hand off to `/vscode-fix-issue` or `/vscode-refactor-code`).
