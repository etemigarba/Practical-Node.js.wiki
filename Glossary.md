# Glossary

**argon2** — A password-hashing function. Slow by design, so guessing is expensive.

**Backpressure** — A slow consumer signalling a fast producer to pause. Respected by `pipeline`, ignored by a manual `.on('data')` loop.

**Bearer token** — A credential sent as `Authorization: Bearer <token>`. Whoever holds it can use it, so it travels only over HTTPS.

**CommonJS (CJS)** — The original Node module system: `require` and `module.exports`.

**Connection pool** — A reused set of database connections. One connection per request would exhaust the server.

**Cursor** — An opaque position marker for pagination. More reliable than `OFFSET`, which drifts as rows are inserted.

**Cluster** — Running one Node process per CPU core, all sharing a listening port.

**ESM** — ECMAScript Modules: `import` and `export`. The default for new code. Requires file extensions in relative imports.

**Event loop** — The cycle that runs timers, I/O callbacks and check callbacks in phases, forever. Blocking it blocks everyone.

**Event loop lag** — How late a timer fires versus when it was scheduled. The first metric to graph.

**Idempotent** — Safe to repeat. `PUT` and `DELETE` should be; `POST` usually is not. Migration runners must be.

**JWT** — A signed token carrying a small payload. Signed, not encrypted: anyone can read it.

**libuv** — The C library giving Node its event loop, async I/O and thread pool.

**Middleware** — A function with `(req, res, next)` that runs in order for each request.

**Migration** — A versioned, committed change to the database schema.

**Microtask** — A promise continuation. Drained between event loop phases, after `nextTick`.

**N+1 query** — Fetching a list, then querying once per item. The classic cause of latency that grows with list size.

**`npm ci`** — Deterministic install straight from the lockfile. What CI should use.

**Parameterised query** — Passing values separately from SQL text (`$1`), so they can never be executed as code.

**p95 / p99** — The latency the slowest 5% and 1% of requests experience. Where users actually feel a system.

**pino** — A fast structured logger that writes JSON to stdout.

**`process.nextTick`** — A queue drained before promises, between every event loop phase.

**REPL** — Node's interactive prompt. Run `node` with no arguments.

**Repository (pattern)** — The one layer that knows how data is stored, so nothing above it does.

**SIGTERM** — The signal a platform sends to ask a process to stop. Arrives on every deploy.

**Stream** — Data handled in chunks rather than all at once. Readable, Writable, Duplex, Transform.

**Transform stream** — A stream that reads, changes and writes — like gzip, or object-to-CSV.

**V8** — Google's JavaScript engine, the part of Node that executes your code.

**`worker_threads`** — Real threads inside one Node process, for CPU-bound work.

**zod** — A schema library used here to validate the environment at boot and request bodies at the edge.
