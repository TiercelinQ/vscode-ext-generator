# VS Code webviews - official standards

> Entries taken from the official VS Code Extension API documentation. Cited by plan sub-tasks (`@references/rules/plan.md` § 4) as `standards/webview.md` § `<ID>`; read the cited entry only, never the whole file. The rules win: when an entry says `Rule:`, apply the rule section, the entry only gives its official origin. Version and check date: `standards/INDEX.md`.

### WEB-01 - A webview is the last resort

Webviews are resource heavy and run in a separate context: use one only when the native API of VS Code is not adequate.

- Source: https://code.visualstudio.com/api/extension-guides/webview#should-i-use-a-webview
- [vérif 2027-01-02]
- Rule: `@references/rules/webview.md` § When a webview, when a native surface

### WEB-02 - Not for promotions, wizards or existing features

Do not use a webview for a promotion, a wizard or a feature VS Code already has (settings, welcome page), and do not open one on an extension update or in every window.

- Source: https://code.visualstudio.com/api/ux-guidelines/webviews
- [vérif 2027-01-02]
- Rule: `@references/rules/webview.md` § When a webview, when a native surface

### WEB-03 - Minimum set of capabilities

A webview has the minimum set of capabilities it needs: leave `enableScripts` off when it runs no script.

- Source: https://code.visualstudio.com/api/extension-guides/webview#security
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 1. Webview isolation (if webview enabled)

### WEB-04 - Limit `localResourceRoots`

`localResourceRoots` controls the local folders a webview can load from, and `[]` blocks them all. Keep it as restrictive as possible; it is no complete protection on its own, a content security policy goes with it.

- Source: https://code.visualstudio.com/api/extension-guides/webview#loading-local-content
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 1. Webview isolation (if webview enabled)

### WEB-05 - Convert local URIs with `asWebviewUri`

A webview cannot read a local resource directly: convert each `file:` URI with `Webview.asWebviewUri`.

- Source: https://code.visualstudio.com/api/extension-guides/webview#loading-local-content
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 1. Webview isolation (if webview enabled)

### WEB-06 - Content security policy in every webview

A content security policy restricts what the webview loads and runs, and disables inline scripts unless it allows them: move scripts and styles to external files.

- Source: https://code.visualstudio.com/api/extension-guides/webview#content-security-policy
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 1. Webview isolation (if webview enabled)

### WEB-07 - External resources over `https` only

Any external resource a webview is allowed to load is loaded over `https`, never `http`.

- Source: https://code.visualstudio.com/api/extension-guides/webview#security
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 6. Network & supply chain

### WEB-08 - Sanitize what goes into the HTML

Sanitize all user input when building the HTML of a webview (file contents, paths and settings included), and never rely on sanitization alone for security.

- Source: https://code.visualstudio.com/api/extension-guides/webview#security
- [vérif 2027-01-02]

### WEB-09 - Keep the VS Code API object private

`acquireVsCodeApi()` can be called only once per session. Keep the object it returns private: never leak it into the global scope.

- Source: https://code.visualstudio.com/api/extension-guides/webview#passing-messages-from-a-webview-to-an-extension
- [vérif 2027-01-02]

### WEB-10 - Messages are JSON-serializable data

`webview.postMessage()` sends JSON-serializable data to the webview: plain objects, not class instances or functions.

- Source: https://code.visualstudio.com/api/extension-guides/webview#scripts-and-message-passing
- [vérif 2027-01-02]
- Rule: `@references/rules/webview.md` § Typed message bridge

### WEB-11 - Keep the panel reference, drop it on dispose

The extension owns its webview panels: a lost reference cannot be recovered, closing the tab destroys the webview, and using a destroyed webview throws. Clear the reference in `onDidDispose`.

- Source: https://code.visualstudio.com/api/extension-guides/webview#lifecycle
- [vérif 2027-01-02]
- Rule: `@references/rules/webview.md` § Lifecycle + disposal

### WEB-12 - Persist with `getState` and `setState`

`getState` and `setState` are the preferred way to keep the state of a webview; it survives the destruction of the content when the panel is hidden.

- Source: https://code.visualstudio.com/api/extension-guides/webview#persistence
- [vérif 2027-01-02]
- Rule: `@references/rules/webview.md` § Typed message bridge

### WEB-13 - `retainContextWhenHidden` costs memory

`retainContextWhenHidden` has a high memory overhead: use it only when the other persistence techniques do not work.

- Source: https://code.visualstudio.com/api/extension-guides/webview#persistence
- [vérif 2027-01-02]
- Rule: `@references/rules/webview.md` § Creation

### WEB-14 - Support the three kinds of themes

A webview works with light, dark and high contrast themes, every element uses the theme colors, and it is tested in high contrast.

- Source: https://code.visualstudio.com/api/extension-guides/webview#loading-local-content
- [vérif 2027-01-02]

### WEB-15 - Accessible views

A webview follows the accessibility guidance: color contrast, ARIA labels, keyboard navigation. VS Code adds `vscode-using-screen-reader` and `vscode-reduce-motion` to the body when the user asks for them.

- Source: https://code.visualstudio.com/api/extension-guides/webview#accessibility
- [vérif 2027-01-02]
