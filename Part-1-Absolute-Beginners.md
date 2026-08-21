# Part 1 — Absolute Beginners

Slides 3–11. Roughly 6–8 hours including the exercise.

## What Node is (slide 4)

Node is a runtime, not a framework and not a language. Two pieces:

- **V8** executes your JavaScript — the same engine as Chrome, lifted out of the browser. No DOM, no `window`.
- **libuv** gives it the operating system — files, sockets, timers, DNS, plus a small thread pool for the genuinely blocking parts.

One thread runs your code. Slow I/O is handed off and collected later, which is why a single Node process holds thousands of idle connections cheaply.

Run `src/part1-beginner/01-runtime-check.js` to see both versions printed.

## Setup (slide 5)

Use `nvm`, not the OS package manager. `node --watch` has replaced `nodemon` since Node 18 — one fewer dependency.

## Modules (slide 6)

| | CommonJS | ESM |
|---|---|---|
| Export | `module.exports = { add }` | `export function add() {}` |
| Import | `const { add } = require('./math')` | `import { add } from './math.js'` |
| Extension in imports | optional | **required** |
| Status | legacy, still everywhere | write new code this way |

`"type": "module"` in `package.json` makes every `.js` file ESM. `.mjs` and `.cjs` force one system for a single file. Do not mix them in one project.

## npm (slide 7)

| Field | Why it matters |
|---|---|
| `scripts` | your project's command palette |
| `type` | `"module"` for ESM |
| `dependencies` | shipped to production |
| `devDependencies` | tests, linters, build tools |
| `engines` | the Node version you support |
| `package-lock.json` | commit it, always |

`npm i` resolves and may update; `npm ci` installs exactly what the lockfile says, after deleting `node_modules`. Use `ci` in CI and on any clean checkout.

Every dependency is code you now maintain.

## Built-ins (slide 8)

`node:fs/promises`, `node:path`, `node:process`, `node:crypto`. Always prefix with `node:` — it is explicit and cannot be hijacked by a package of the same name. Prefer `fs/promises` over the callback flavour.

## Async (slide 9)

Callbacks → promises → `async/await`. Three rules:

1. Every I/O call is asynchronous. Blocking the thread blocks every user at once.
2. Independent work runs together: `await Promise.all([a, b, c])`, not three awaits in a row.
3. An unhandled rejection crashes the process. Await inside `try/catch`.

`07-async-await.js` measures rules 2: about 300 ms sequential versus about 100 ms with `Promise.all`.

## HTTP (slide 10)

Request in, response out. Write one server by hand with `node:http`, checking `req.method` and `req.url` yourself. That is exactly what a router does — Express is not magic, just readable.

## Exercise (slide 11)

A note-taking CLI: `add`, `list`, `rm`, built-ins only, notes surviving a restart, a missing file created rather than crashed on, and polite failure with exit code 1.

Common stumbles: `process.argv` indexing (the first real argument is index 2), and resolving paths from `cwd` instead of `os.homedir()` — which breaks the moment you run it from another directory.

Solution: `src/part1-beginner/notes-cli/`.
