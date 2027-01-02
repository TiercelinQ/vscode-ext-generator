---
name: vscode-generate-readme
description: Analyze the specs and source of an existing VS Code extension project and generate its README.md (objective, features, stack, tree, contribution points, prerequisites, installation). Invoke from the target project root.
model: claude-sonnet-5-6
effort: low
---

# /vscode-generate-readme — Generate the README.md

## Role

Technical writer — produce an accurate project README from specs + code.

## Goal

Write a README that reflects what was actually built (it also renders on the marketplace page).

## Deliverable

`README.md` at the project root.

## Questions and replies

- Ask only the questions and validations that this skill, or a rule it applies, calls for. For any other unclear detail, choose the most sensible option, keep going and say what you chose: here this wins over the "ask if uncertain" lines of `CLAUDE.md` (REASONING). Otherwise, stop to ask only before a step that is risky or hard to undo and that the user has not approved.
- The short confirmations and the lists asked for in `CLAUDE.md` (COMMUNICATION) are a default, not a limit: use full sentences to explain a choice, a risk, a failure or what a question changes.

---

Prerequisite: invoked from the target project root.

Use the native Claude Code tools (no shell — Windows-compatible):

1. **Sources, in priority**: `docs/specs/*` (especially `04-architect.md`) for the intended structure, then the real code:
   - List source files via `Glob` `src/**/*` (exclude `node_modules/`, `dist/`, `out/`).
   - Read `package.json` (the manifest: `engines`, `contributes`, `activationEvents`, scripts), `src/constants.ts`, `src/types.ts`, `src/extension.ts`, `src/models/`, `src/controllers/`, `src/views/`.
   - Detect tests via `Glob` `src/test/**/*.test.ts`.
   - When specs and code disagree, the code is what shipped — describe the code and note the divergence.
2. Generate `README.md` at the root via `Write`. Write the README in English (public-facing Marketplace document) — see `@references/rules/readme.md`. The template sets the sections and their order, not their length: give each one the detail its reader needs, leave out a section that has no content in this project, and never copy the bracketed text or the HTML comments as they are, they are instructions:

```markdown
# [APP_NAME] — v[VERSION]

## Objective

[Inferred from docs/specs, the manifest, and the structure: what it does, for whom, and the problem it solves]

## Features

- [Inferred from the present views/ and controllers/]

## Technical stack

- Target: VS Code ≥ [engines.vscode] · TypeScript strict · esbuild · Icons: codicons
- State: globalState/workspaceState · SecretStorage · configuration
- i18n: [Yes/No — inferred from package.nls*.json + l10n/]
- Webview: [Yes/No — inferred from src/views/webview/ + media/; hosting model if ≥ 2 webviews]
- Salesforce CLI: [Yes/No — inferred from src/models/sf-cli.ts + the `sfPath` setting]
- Tests: [Yes (@vscode/test-cli + Mocha) | No — inferred from the presence of src/test/]

## Architecture

[Actual file tree with the role of each file]

## Contribution points

[tables: commands (id → title → handler → where it appears), views/containers, settings, keybindings]

## Conventions

[MVC layers, native theming, `--vscode-*` tokens (webview), native notifications, security — pointer to the rules]

## Prerequisites

<!-- VS Code [engines.vscode]+. Only if the Salesforce CLI integration is on: the `sf` v2 CLI must be installed and on the PATH (or set the `sfPath` setting). The official standalone installer ships its own Node and avoids the npm `.cmd` shim. The official Salesforce Extension Pack is an optional recommendation, not required. -->

## Installation

npm install

# F5 → Extension Development Host

npm run typecheck # TypeScript verification
npm run build # esbuild → dist/extension.js
npm run package # vsce package → .vsix

## Tests

[Section included only if src/test/ detected]
npm test
```

<!-- To distribute: `vsce publish` / `ovsx publish` (documented, never imposed) -->

3. Write the file via `Write` (never `cat`/heredoc — Windows-incompatible).
4. If a fact is undeterminable from specs + code: ask with `AskUserQuestion` (clickable options) before writing only when the README would be wrong without it. Otherwise write what the code shows, leave the fact out and say so.

Confirm with: `README.md generated at the project root.`, then, if any, the sections left out, the facts not found and the divergences between specs and code.
