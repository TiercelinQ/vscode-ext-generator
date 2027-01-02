---
name: vscode-p5-development
description: Phase 5 of the VS Code extension generation cycle. Runs the validated creation plan (docs/plans/000-create-<app-slug>.md) task by task through the vscode-executor agent, keeps the living S0 session, runs the full verification, then writes the delivery files (README, generated CLAUDE.md, changelog and its root mirror, .claude/settings.json, frozen S0) and builds the .vsix. Invoke once the Phase 4 contract, solution design and plan are validated.
model: claude-sonnet-5-6
effort: high
---

# /vscode-p5-development - Plan execution and delivery

## Role

Delivery lead - run the validated plan to the letter through the executor, then deliver the extension in a clean, buildable, packageable state.

## Goal

Execute every task of the creation plan without pause, stop only on the conditions of `@references/rules/plan.md` § 8, and deliver a verified extension with its delivery files and its `.vsix`.

## Deliverable

The full project source on disk (written by the executor) + every box of the plan ticked + `README.md` + verified build + delivery files + `.vsix`.

## Questions and replies

- Ask only the questions and validations that this skill, or a rule it applies, calls for. For any other unclear detail, choose the most sensible option, keep going and say what you chose: here this wins over the "ask if uncertain" lines of `CLAUDE.md` (REASONING). Otherwise, stop to ask only before a step that is risky or hard to undo and that the user has not approved.
- A gap in the contract, the solution design or the plan is not such a detail: it stays a stop (Stop protocol below).
- The short confirmations and the lists asked for in `CLAUDE.md` (COMMUNICATION) are a default, not a limit: use full sentences to explain a choice, a risk, a failure or what a question changes.

---

**Phase banner (show first)** — before anything else, output the phase banner as plain Markdown in the user's language, **never inside a code block or fenced block**. Three blocks, each on its own line: (1) H2 heading: Phase 5/5 — Development; (2) progress line: Scoping ✓ · Features ✓ · Surfaces ✓ · Architecture ✓ · ▶ Development; (3) intent in italics: Execute the plan, then package the .vsix. See `## PIPELINE` in `CLAUDE.md`.

## Entry check

- Project root: the one chosen at the start of the flow (via `/vscode-app` or `/vscode-p1-scoping`). If it was not set in this flow, ask for it once, as plain text: `Destination folder for the files? (e.g. C:\projects\MyExtension)`.
- If any of `docs/specs/01-scoping.md`, `02-featuring.md`, `03-surfaces.md`, `04-architect.md` or `05-solution-design.md` is missing, stop: name the missing file and the phase that writes it (`/vscode-p1-scoping` to `/vscode-p4-architect`), point to `/vscode-show-state`, and never rebuild a spec from memory.
- The creation plan `docs/plans/000-create-<app-slug>.md` must exist with `Status: validated`, `in-progress` or `blocked`. Missing or `draft`: stop and route to `/vscode-p4-architect` (plan validation). `done` with a frozen S0: the extension is already delivered; route to `/vscode-load-project`, and start a new creation cycle only on an explicit user request.
- The locked options (i18n, tests, webview and hosting model, Salesforce CLI, icon, engine floor) come from section `## 8.` of `04-architect.md`.
- At start, read `@references/rules/plan.md` and `@references/rules/verification.md`. The code rules are applied by the executor through the `Apply` lines of the plan; this skill reads `@references/rules/versioning.md` and `@references/rules/readme.md` for the delivery files.

## Living S0 session

- `docs/sessions/SESSION_[app_name]_S0.md` is created at the start of Phase 5 if absent (create `docs/sessions/`), from the `/vscode-save-session` template (that skill stays the single source of the format) with `[N]` **forced to `0`** and the S0 status line set to `living`.
- It is rewritten whenever something new must be recorded (a validated deviation, a decision taken on a stop, an open point) and at every stop. It points to the plan for the progress and never copies its boxes.
- A living S0 means an interrupted run: Phase 5 resumes from S0 and the plan, it never overwrites them. S0 is frozen at the end of Phase 5 (status line `frozen on <YYYY-MM-DD>`). `S0` is reserved for this session; manual `/vscode-save-session` saves keep numbering from `1`.

## Execution

- Resume: if the plan has ticked boxes, announce `Resuming at T<n>.<m> - <title>` (in the user's language) and start from the first unticked sub-task. Never redo a ticked sub-task.
- For each parent task, in plan order: announce `Task N/[total] - [title]` (in the user's language), then call the `vscode-executor` agent (Agent tool, `subagent_type: vscode-executor`) with the project root, the plan path, the task ID and the generator's `.claude/` folder (`${CLAUDE_SKILL_DIR}/../..`). One call per parent task.
- Read its report. `done`: chain to the next task without pause or confirmation. `blocked`: apply the stop protocol below.
- No `/vscode-save-session` offer during Phase 5: the living S0 and the plan already hold the state.

## Stop protocol

The executor stops only on the conditions of `@references/rules/plan.md` § 8 and writes the `Blocked` section of the plan. Then:

1. Show the user the blocked sub-task, the cause and the quoted output if any, in the user's language.
2. Ask with `AskUserQuestion` (the option the sources suggest first, marked recommended). Free text only for a non-enumerable answer.
3. A contract or solution design change follows the deviation protocol of `/vscode-p4-architect`: declare it with its justification, get explicit validation, record it in `04-architect.md` or `05-solution-design.md` and in S0. Each validated deviation goes into the `Deviations` list of the generated `CLAUDE.md`. The plan change is written as new sub-tasks (`@references/rules/plan.md` § 7), never by editing an `Implement` line.
4. Clear `Blocked`, set `Status: in-progress`, rewrite S0, and call the executor again on the same task.

## Anti-patterns - what NOT to do

- **Do not** write application code yourself: every source file comes from an executor call on a plan sub-task.
- **Do not** deviate from `docs/specs/04-architect.md` or `05-solution-design.md` silently, and do not let the executor fill a gap: a missing decision is a stop.
- **Do not** skip, reorder or merge plan tasks.
- **Do not** mark the work done while `@references/rules/verification.md §A` is failing or a box of the plan is unticked.

## End of plan - verification

Once the executor reports the last task `done`:

- Run the full verification of `@references/rules/verification.md` §A except `npm run package`, which waits for the delivery files (blocking when the env is available) and the end-of-plan cross-file checks of §B (items 9 to 17, plus the per-domain checks). Before the §B read-through, run `node "${CLAUDE_SKILL_DIR}/../../scripts/static-checks.mjs" <project-root>`, `node "${CLAUDE_SKILL_DIR}/../../scripts/check-ids.mjs" <project-root>` (point 9) and `node "${CLAUDE_SKILL_DIR}/../../scripts/check-contract.mjs" <project-root>` (file part of point 11): each finding is a discrepancy unless it is a tolerated case of `@references/rules/verification.md` §B, which stays judged by reading; exit 0 clears only the searched points, not §B. At this stage the delivery files do not exist yet: point 15 (changelog, root mirror) and the `[missing]` lines of these files are left for the second run, after they are written. If Node is not available or a script exits 4, do the read-through alone.
- A discrepancy is fixed by a new sub-task appended to the plan (`@references/rules/plan.md` § 7) and executed by the executor, then the full verification runs again.
- Set `Status: done` in the plan.

## Delivery files (after the plan)

- Install and run instructions in the README installation section (`@references/rules/readme.md`): `npm install`, F5 (Extension Development Host), `typecheck`, `lint`, `build`, `package`, plus `npm test` if tests enabled.
- **Changelog + version (canonical + root mirror)** per `@references/rules/versioning.md` — **in English**, Keep a Changelog shape. Write **two** files:
  - **`docs/release/CHANGELOG.md`** — the **canonical** source of truth (create `docs/release/`): the preamble, an empty `## [Unreleased]`, and the initial `## [1.0.0] - <YYYY-MM-DD>` block with `### Added` / `- Initial release.`. Later releases are cut with `/vscode-release`.
  - **`CHANGELOG.md`** at the extension root — the **derived mirror** required by vsce/marketplace: the released blocks only (no `## [Unreleased]`), regenerated from the canonical. At initial delivery it holds the single `## [1.0.0] - <YYYY-MM-DD>` block. `.vscodeignore` excludes `docs/**`, so this root file is what SHIPS in the `.vsix` and renders on the marketplace page.
    The `1.0.0` in both files matches the extension version in `package.json` `"version"`.
- `README.md` written automatically at the project root, in English (`@references/rules/readme.md`): objective, features, stack, tree, contribution points (commands/views/settings/keybindings), prerequisites (the `sf` CLI + optional Salesforce pack recommendation if the integration is on), installation, run (F5), build, package.
- **`CLAUDE.md`** written at the generated project root (in the user's language), recording the extension's identity for future sessions:

  ```markdown
  # [nom-extension]

  ## Origin

  Framework: vscode v[framework version]

  ## Business context

  [What the extension does — synthesized from docs/specs/02-featuring.md: objective + key features]

  ## Deviations from the framework

  - None

  ## Maintenance

  - Load the project first: `/vscode-load-project`
  - Change it: `/vscode-add-feature` · `/vscode-fix-issue` · `/vscode-refactor-code` (each records the change under `[Unreleased]` in `docs/release/CHANGELOG.md`; the version does not move)
  - Verify: `/vscode-run-tests`
  - Publish a version: `/vscode-release` (turns the accumulated `[Unreleased]` changelog into a dated version and raises the version number)
  ```

  `[nom-extension]` = `displayName`. `[framework version]` = the `Framework version:` value at the top of the generator's `CLAUDE.md`, not the extension's own version (which starts at 1.0.0 in `package.json` / `docs/release/CHANGELOG.md`). Replace the `Deviations` list with every deviation validated via the Phase 4/5 deviation protocol (`- [deviation] — reason: [justification]`); if none, keep `- None`.

- **`.claude/settings.json`** written at the generated project root so the extension stays self-enforced in later maintenance sessions. Run `node "${CLAUDE_SKILL_DIR}/../../scripts/write-delivery-files.mjs" <project-root>`. Template: `.claude/templates/delivery/settings.delivered.json`, whose `Stop` hook runs `npm run lint`, the fast static check at the end of each turn. Note in the README that the user can tune or remove the hook. If Node cannot run the script, say so and copy the template by hand (shell copy).

  **Deny anchoring (deliberate):** no deny pattern may ever match `docs/release/CHANGELOG.md` (written at delivery and by the maintenance/release skills). A build-output deny whose folder name could collide with it (e.g. `release/`) is **anchored to the project root** — `Write(release/**)`, never the unanchored `Write(**/release/**)`. Keep this anchoring when adding deny patterns.

- **`docs/sessions/SESSION_[app_name]_S0.md`** frozen: rewritten one last time from the `/vscode-save-session` template with `Completed phase: 5 - Development`, `Next phase: - (delivered - maintenance via /vscode-load-project)`, the creation plan listed as `done`, locked decisions, validated deviations and open points filled, and the status line `frozen on <YYYY-MM-DD>`. It lives under `docs/`, so `.vscodeignore` already keeps it out of the `.vsix`.
- Confirm `docs/specs/` is present and consistent with the delivered code, then run `static-checks.mjs` and `check-contract.mjs` again: point 15 (versions, root mirror) and the delivery files must be clean.
- **`.vsix` packaging**: last step, once the README, the `LICENSE` and the root `CHANGELOG.md` exist: run `npm run package` (`vsce package`) to produce the `.vsix` at the project root. A failure is blocking and fixed like any discrepancy (new plan sub-task). Document the publication commands without imposing a target: `vsce publish` (VS Code Marketplace, needs a publisher + PAT) and `ovsx publish` (Open VSX). Publication itself is the user's call — never auto-published.

## Final delivery summary

Once the plan is `done` and the delivery files are written, close Phase 5 with a **delivery summary** in the user's language. **Make every file and the project folder a clickable Markdown link** `[label](path)`, each path pointing to the real on-disk location under the project root (relative to the project root, or absolute if the project root lies outside the current workspace). **Valid link syntax (mandatory)**: a Markdown link destination cannot contain spaces unless wrapped in angle brackets. When the path contains spaces (typical of absolute Windows paths), wrap the destination in `<…>` and use forward slashes, e.g. `[README.md](<E:/Informatique/1-projects/.../my-extension/README.md>)`. Without spaces, a plain relative path is fine. List:

- **Project folder** — the project root (clickable).
- **README.md** — how to run, stack, tree, contribution points (clickable).
- **Generated `CLAUDE.md`** — the extension identity for future sessions (clickable).
- **Documentation - phase specs and plan** - one clickable link each: `docs/specs/01-scoping.md`, `docs/specs/02-featuring.md`, `docs/specs/03-surfaces.md`, `docs/specs/04-architect.md`, `docs/specs/05-solution-design.md`, the plan `docs/plans/000-create-<app-slug>.md`, plus the frozen session `docs/sessions/SESSION_[app_name]_S0.md`.
- **The `.vsix`** — the packaged artifact (clickable, if produced).
- **How to run** — the key commands (also in the README):

  ```
  npm install
  # F5 → Extension Development Host
  npm run package      # → .vsix
  ```

  (+ `npm test` if tests enabled. `vsce publish` / `ovsx publish` to distribute — on the user's decision.)
  (+ the `sf` CLI must be installed if the Salesforce integration is on.)

- **Maintenance & release** — after delivery: `/vscode-load-project` first, then `/vscode-add-feature` · `/vscode-fix-issue` · `/vscode-refactor-code` to change it, `/vscode-run-tests` to verify, and `/vscode-release` to publish a version (it turns the accumulated `[Unreleased]` changelog into a dated version and raises the number). The same reminder is recorded in the generated `CLAUDE.md`.

The summary points to the documents; it does not restate them.

## Post-delivery adjustments

- Before the delivery summary: a discrepancy is fixed by a new plan sub-task executed by the executor (see End of plan), then the cleanup report (`@references/rules/architecture.md`) and the offer `Do you want to remember this point? /vscode-save-memory`.
- After the delivery summary, Phase 5 is closed: route any change to `/vscode-fix-issue` or `/vscode-add-feature`, which record it under `[Unreleased]` in `docs/release/CHANGELOG.md` and refresh the README when needed.
