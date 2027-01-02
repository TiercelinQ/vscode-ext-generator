# Node.js - official standards

> Entries taken from the official Node.js API documentation. Cited by plan sub-tasks (`@references/rules/plan.md` § 4) as `standards/node.md` § `<ID>`; read the cited entry only, never the whole file. The rules win: when an entry says `Rule:`, apply the rule section, the entry only gives its official origin. Version and check date: `standards/INDEX.md`.

### NODE-01 - Never pass unsanitized input to a shell

`child_process.exec()` runs its command through a shell, and so does `spawn()` with the `shell` option: never pass unsanitized user input to them, since shell metacharacters can trigger arbitrary command execution.

- Source: https://nodejs.org/docs/latest-v24.x/api/child_process.html#child_processexeccommand-options-callback
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 3. Process execution (if Salesforce CLI or any CLI)

### NODE-02 - Spawn without a shell, arguments as an array

`execFile()` and `spawn()` start the file directly, without a shell by default. Passing `args` together with `shell: true` is deprecated.

- Source: https://nodejs.org/docs/latest-v24.x/api/child_process.html#child_processexecfilefile-args-options-callback
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 3. Process execution (if Salesforce CLI or any CLI)

### NODE-03 - `.bat` and `.cmd` files on Windows

`.bat` and `.cmd` files are not executable on their own without a terminal, and spawning them with the `shell` option is not recommended (DEP0190). The `sf` CLI shim is such a file: it goes through the runner of its rule.

- Source: https://nodejs.org/docs/latest-v24.x/api/child_process.html#spawning-bat-and-cmd-files-on-windows
- [vérif 2027-01-02]
- Rule: `@references/rules/sf-cli.md` § Principle

### NODE-04 - Listen to `'error'`, read the output on `'close'`

`'error'` is emitted when the process could not be spawned, and `'exit'` may or may not follow it. On `'exit'` the stdio streams may still be open; `'close'` comes after the process has ended and its streams are closed: parse the collected output there.

- Source: https://nodejs.org/docs/latest-v24.x/api/child_process.html#event-close
- [vérif 2027-01-02]
- Rule: `@references/rules/sf-cli.md` § Principle

### NODE-05 - Always consume the output of a child process

The pipes of a child process have a limited capacity: if its `stdout` is not read, the child blocks once the pipe is full. Use `stdio: 'ignore'` for an output that is not consumed.

- Source: https://nodejs.org/docs/latest-v24.x/api/child_process.html#child-process
- [vérif 2027-01-02]

### NODE-06 - One spelling per environment variable on Windows

On Windows, environment variables are case-insensitive: when `env` holds several spellings of one key (`PATH` and `Path`), only the first in lexicographic order reaches the child process.

- Source: https://nodejs.org/docs/latest-v24.x/api/child_process.html#child-process
- [vérif 2027-01-02]

### NODE-07 - `path.join` normalizes and needs strings

`path.join()` joins its segments and normalizes the result; it throws a `TypeError` if a segment is not a string.

- Source: https://nodejs.org/docs/latest-v24.x/api/path.html#pathjoinpaths
- [vérif 2027-01-02]

### NODE-08 - `path.resolve` builds an absolute path

`path.resolve()` processes its arguments from right to left until it has built an absolute path, and falls back on the current working directory.

- Source: https://nodejs.org/docs/latest-v24.x/api/path.html#pathresolvepaths
- [vérif 2027-01-02]

### NODE-09 - `path.isAbsolute` is no traversal guard

`path.isAbsolute()` is not safe for mitigating path traversal: resolve the path, then check that it stays under the allowed directory.

- Source: https://nodejs.org/docs/latest-v24.x/api/path.html#pathisabsolutepath
- [vérif 2027-01-02]
- Rule: `@references/rules/security.md` § 5. Workspace & filesystem

### NODE-10 - Windows and POSIX paths

`path` behaves according to the current OS; use `path.win32` or `path.posix` when a result must not depend on it.

- Source: https://nodejs.org/docs/latest-v24.x/api/path.html#windows-vs-posix
- [vérif 2027-01-02]
