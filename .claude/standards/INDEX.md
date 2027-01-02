# Official standards - VS Code extension (INDEX)

> Catalog of official standards for the generated extension, each entry taken from the official documentation of its technology. Cited by plan sub-tasks next to the rules (`@references/rules/plan.md` § 4) and read **by entry, never whole**: read this file first, then only the entry a plan cites.
> The rules win. The rules are the generator's decisions; an entry gives the official origin of a practice. When an entry says `Rule:`, apply that rule section. A recommendation that contradicts a rule is not in this catalog.
> Checked on 2027-01-02 against: VS Code Extension API pages dated 2026-12-15 · TypeScript docs (the tsconfig reference describes 7.1, stack `^6`) · Node.js API docs v24.24.0 (the extension host runs the Node version of the `engines.vscode` floor: check a recent API against it). Version and freshness live here only; re-check after 3 months (`[vérif]` convention).

## Entry format

Each entry is a `### <ID> - <title>` heading, the standard in 1 to 3 sentences, then:

- `Source:` the official page (with its section anchor when there is one);
- `[vérif AAAA-MM-JJ]` the date the entry was checked on that page;
- `Rule:` (optional) the rule section that already covers it and wins.

IDs are stable and never reused. A plan cites an entry as `standards/<file>.md` § `<ID>`.

## Topic → file map

| You need… | File | IDs | Source |
|---|---|---|---|
| Activation, manifest, commands, `when` clauses, tree views, storage, notifications, Workspace Trust, telemetry, bundling, packaging | `extension-api.md` | `EXT-01` to `EXT-28` | code.visualstudio.com/api (references, extension-guides, ux-guidelines, working-with-extensions) |
| Webviews: when to use one, resources, CSP, messages, lifecycle, state, themes, accessibility | `webview.md` | `WEB-01` to `WEB-15` | code.visualstudio.com/api (extension-guides/webview, ux-guidelines/webviews) |
| TypeScript strict flags, `any`, `unknown`, narrowing, type predicates, assertions, exhaustive `switch` | `typescript.md` | `TS-01` to `TS-13` | typescriptlang.org (tsconfig reference, handbook) |
| Node.js child processes, environment, paths | `node.md` | `NODE-01` to `NODE-10` | nodejs.org/docs/latest-v24.x/api (child_process, path) |
