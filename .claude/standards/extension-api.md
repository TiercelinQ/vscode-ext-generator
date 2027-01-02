# VS Code extension API and guidelines - official standards

> Entries taken from the official VS Code Extension API documentation. Cited by plan sub-tasks (`@references/rules/plan.md` § 4) as `standards/extension-api.md` § `<ID>`; read the cited entry only, never the whole file. The rules win: when an entry says `Rule:`, apply the rule section, the entry only gives its official origin. Version and check date: `standards/INDEX.md`.

### EXT-01 - Let VS Code generate the activation events

Since VS Code 1.74, a command or a view contributed by the extension activates it without an `onCommand` or `onView` entry in `activationEvents`.

- Source: https://code.visualstudio.com/api/references/activation-events#onCommand
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § Activation events

### EXT-02 - `*` only when nothing else works

The `*` event activates the extension whenever VS Code starts: use it only when no other combination of activation events works; listening to several specific events is preferable.

- Source: https://code.visualstudio.com/api/references/activation-events#Start-up
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § Activation events

### EXT-03 - `onStartupFinished` runs after the startup

`onStartupFinished` activates the extension some time after VS Code starts, once all the `*` extensions have finished activating.

- Source: https://code.visualstudio.com/api/references/activation-events#onStartupFinished
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § Activation events

### EXT-04 - `deactivate` returns a promise when the cleanup is asynchronous

An extension exports `deactivate()` from its main module for its cleanup on shutdown, and must return a `Promise` from it if that cleanup is asynchronous.

- Source: https://code.visualstudio.com/api/references/activation-events#Start-up
- [vérif 2027-01-02]

### EXT-05 - `engines.vscode` names a minimum version

`engines.vscode` gives the VS Code versions the extension is compatible with and cannot be `*`; `^1.96.0` means a minimum version of 1.96.0.

- Source: https://code.visualstudio.com/api/references/extension-manifest
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § Identity + engine

### EXT-06 - A user-facing command needs its contribution

`registerCommand` binds an id to a handler; the command becomes discoverable by users only with a matching `contributes.commands` entry in `package.json`.

- Source: https://code.visualstudio.com/api/extension-guides/command#creating-new-commands
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § Contribution rules

### EXT-07 - Register a command id once

Registering a command with an existing command identifier twice causes an error.

- Source: https://code.visualstudio.com/api/references/vscode-api
- [vérif 2027-01-02]

### EXT-08 - Handler arguments depend on the caller

The arguments a command handler receives depend on how the command is invoked: none from the Command Palette, a context object from a menu, the elements of a JSON array from a URI, whatever the caller gives to `executeCommand`.

- Source: https://code.visualstudio.com/api/extension-guides/command
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 2. Untrusted input validation

### EXT-09 - Name a command after its action

A command title starts with a verb, names its target with a noun, uses title-style capitalization and does not contain the word "command".

- Source: https://code.visualstudio.com/api/extension-guides/command#naming-conventions
- [vérif 2027-01-02]

### EXT-10 - Own context keys through `setContext`

When no built-in context key fits a `when` clause, the extension defines its own with the `setContext` command. `&&` binds more tightly than `||`: add parentheses to group otherwise.

- Source: https://code.visualstudio.com/api/references/when-clause-contexts
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § Contribution rules

### EXT-11 - Target tree items with `contextValue`

Set `TreeItem.contextValue`, then match it with the `viewItem` key in the `when` clause of a `view/item/context` menu entry.

- Source: https://code.visualstudio.com/api/extension-guides/tree-view#view-actions
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § Contribution rules

### EXT-12 - Refresh a tree through `onDidChangeTreeData`

A `TreeDataProvider` implements `getChildren` and `getTreeItem`; when its data can change, it also implements `onDidChangeTreeData`, which tells VS Code to update the view.

- Source: https://code.visualstudio.com/api/extension-guides/tree-view#treedataprovider
- [vérif 2027-01-02]

### EXT-13 - `createTreeView` only for the `TreeView` API

Use `window.createTreeView` instead of `window.registerTreeDataProvider` when the code needs to act on the view itself; otherwise the provider registration is enough.

- Source: https://code.visualstudio.com/api/extension-guides/tree-view#treeview
- [vérif 2027-01-02]

### EXT-14 - Key/value state or files

`workspaceState` and `globalState` hold key/value pairs; `storageUri` and `globalStorageUri` point to local directories for large files. `setKeysForSync` selects the `globalState` keys that follow the user across machines.

- Source: https://code.visualstudio.com/api/extension-capabilities/common-capabilities#data-storage
- [vérif 2027-01-02]
- Rule: `@references/rules/state.md` § Memento wrapper

### EXT-15 - Secrets in `ExtensionContext.secrets`

`ExtensionContext.secrets` is the global, encrypted storage for sensitive information; its content is not synced across machines.

- Source: https://code.visualstudio.com/api/extension-capabilities/common-capabilities#data-storage
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 4. Secrets

### EXT-16 - Give each setting its scope

A setting without a `scope` is `window`, which a workspace can set. `application` settings are set in user settings only, `machine` settings in user or remote settings only.

- Source: https://code.visualstudio.com/api/references/contribution-points
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § Contribution rules

### EXT-17 - Notify only when necessary

Send a notification only when it is necessary, one at a time, never repeatedly, without an action button that does nothing.

- Source: https://code.visualstudio.com/api/ux-guidelines/notifications
- [vérif 2027-01-02]
- Rule: `@references/rules/errors.md` § Surfaces

### EXT-18 - Modal dialogs for an immediate decision

Use a modal dialog only when immediate user input is needed, never for a message without a decision, for several confirmation steps in a row, or for an action the user did not start.

- Source: https://code.visualstudio.com/api/ux-guidelines/notifications
- [vérif 2027-01-02]
- Rule: `@references/rules/errors.md` § Surfaces

### EXT-19 - A progress notification ends and can be cancelled

A progress notification gives details as the work advances and a cancel action when it applies, and it never stays open once the work is over.

- Source: https://code.visualstudio.com/api/ux-guidelines/notifications
- [vérif 2027-01-02]
- Rule: `@references/rules/errors.md` § Rules

### EXT-20 - Declare the Workspace Trust support

An extension with a `main` entry point and no `capabilities.untrustedWorkspaces` is disabled in Restricted Mode. Declare `supported` as `true`, `false` or `'limited'`, with a `description` for the last two.

- Source: https://code.visualstudio.com/api/extension-guides/workspace-trust#onboarding
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 5. Workspace & filesystem

### EXT-21 - Block the action, not only its button

Hiding a command with `isWorkspaceTrusted` is not enough, since a hidden command can still be called: also check `workspace.isTrusted` in the code, or do not register the command.

- Source: https://code.visualstudio.com/api/extension-guides/workspace-trust#workspace-trust-api
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 5. Workspace & filesystem

### EXT-22 - Restrict the settings a workspace may not set

A malicious workspace can override a setting that feeds a command line. Declare `supported: 'limited'` and list the setting in `restrictedConfigurations`: in Restricted Mode the extension does not receive its workspace value.

- Source: https://code.visualstudio.com/api/extension-guides/workspace-trust#onboarding
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 3. Process execution (if Salesforce CLI or any CLI)

### EXT-23 - Telemetry follows `isTelemetryEnabled`

An extension that sends telemetry respects `isTelemetryEnabled` and `onDidChangeTelemetryEnabled`, even when it has its own setting, collects as little as possible and never personally identifiable information.

- Source: https://code.visualstudio.com/api/extension-guides/telemetry
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 7. Misc

### EXT-24 - Bundle the code, keep `vscode` external

Loading many small files is slower than loading one large file: bundle the extension, and exclude the `vscode` module, which the runtime provides.

- Source: https://code.visualstudio.com/api/working-with-extensions/bundling-extension#using-esbuild
- [vérif 2027-01-02]
- Rule: `@references/rules/config.md` § esbuild

### EXT-25 - esbuild does not check the types

esbuild strips the type declarations without any type check: run `tsc --noEmit` separately.

- Source: https://code.visualstudio.com/api/working-with-extensions/bundling-extension#using-esbuild
- [vérif 2027-01-02]
- Rule: `@references/rules/config.md` § TypeScript

### EXT-26 - Leave the bundled inputs out of the package

Everything bundled into `dist/extension.js` is excluded through `.vscodeignore`, the `node_modules` folder first.

- Source: https://code.visualstudio.com/api/working-with-extensions/bundling-extension#publishing
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § .vscodeignore

### EXT-27 - Marketplace files

The icon is a PNG of at least 128x128 pixels, never an SVG; the images of `README.md` and `CHANGELOG.md` use `https` URLs; a `LICENSE` file sits at the root; the version is `major.minor.patch` without a pre-release tag.

- Source: https://code.visualstudio.com/api/working-with-extensions/publishing-extension
- [vérif 2027-01-02]
- Rule: `@references/rules/manifest.md` § Identity + engine

### EXT-28 - Tests run in the Extension Development Host

Integration tests run in the Extension Development Host, a special VS Code instance with full access to the API; `@vscode/test-cli` reads `.vscode-test.mjs` and runs Mocha.

- Source: https://code.visualstudio.com/api/working-with-extensions/testing-extension
- [vérif 2027-01-02]
- Rule: `@references/rules/tests.md` § Non-negotiable stack
