# Part 3 — Advanced

Slides 22–29. This is where mid-level developers usually have gaps. Slow down on the event loop.

## The event loop (slide 23)

Phases, in order, repeating:

| Phase | Runs |
|---|---|
| timers | `setTimeout`, `setInterval` |
| pending | deferred OS callbacks |
| **poll** | I/O — where the time is actually spent |
| check | `setImmediate` |
| close | socket close events |

Between every phase, the `nextTick` queue drains first, then the promise queue.

```js
setTimeout(() => console.log('timeout'));
setImmediate(() => console.log('immediate'));
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('sync');
// sync → nextTick → promise → timeout → immediate
```

**Two caveats worth teaching.** At the top level of an ES module, `promise` prints before `nextTick`, because the module body is already evaluated inside a promise job. And inside an I/O or timer callback, `immediate` beats `timeout`, because the loop is already past the timers phase. Run `01-event-loop-order.cjs` then `01b-event-loop-caveats.js`.

**Blocking is contagious.** A 200 ms synchronous loop delays every timer, every socket and every waiting request. The usual suspects: `JSON.parse` on huge payloads, synchronous crypto, regex backtracking, `fs.readFileSync`. Event loop lag is the first metric to graph.

## Streams (slide 24)

Process data you cannot fit in memory. Four kinds: Readable, Writable, Duplex, Transform — and sockets and HTTP bodies are already streams.

Use `pipeline` from `node:stream/promises`, not `.pipe()`. `pipeline` propagates errors and destroys every stream on failure; `.pipe()` does neither.

**Backpressure** is the slow end telling the fast end to pause. `pipeline` respects it; a manual `.on('data')` loop does not.

`03-stream-pipeline.js` writes 500,000 rows and gzips them with a few megabytes of heap growth. The same code handles 10 GB.

## Concurrency (slide 25)

| Tool | For | Note |
|---|---|---|
| `worker_threads` | CPU work, same process | Real threads; pool them, creation is not free |
| `cluster` | one process per core, sharing a port | No shared state; PM2 or the platform usually does this |
| `child_process` | running a different program | `execFile` with an argument array, never `exec` with a template string |

I/O-bound? Node is already concurrent — change nothing. CPU-bound? Move the work off the event loop. Most teams reach for `cluster` when their real problem is a missing database index.

## Performance (slide 26)

1. **Measure** — get a baseline under load. Watch p95 and p99; the mean hides the pain.
2. **Locate** — `--cpu-prof`, `--inspect`, two heap snapshots compared by retained size.
3. **Fix** — usually a missing index, an N+1 query, or something buffered that should stream.

Never optimise from intuition. The bottleneck is almost never where it feels like it is.

## Security (slide 27)

1. Validate every input — schema at the edge, reject unknown fields
2. Parameterise every query — no built SQL, no user input in a shell command
3. Set headers and CORS — `helmet()`, an explicit origin allowlist, never a wildcard with credentials
4. Cap what you accept — a body limit and a rate limiter on auth routes
5. Protect secrets — env vars only, redacted in logs, rotated the moment one leaks
6. Keep dependencies honest — commit the lockfile, `npm audit` in CI, non-root container

Working assumption: every field is hostile and every dependency is code you did not read.

## Production (slide 28)

A small, non-root, multi-stage container. A `/health` endpoint that returns 200 only when dependencies are reachable. Structured logs as JSON to stdout. Metrics and traces from day one, not after the first outage.

And graceful shutdown: `SIGTERM` arrives on **every deploy**. Stop accepting connections, let in-flight work finish, drain the pool, exit 0. Handling it is the difference between a rollout and an outage.

## Capstone (slide 29)

Containerise the Notes API and deploy it behind HTTPS. Add one feature that must stream (CSV export of every note) and one that must not block (a worker that hashes attachments). Load-test it, graph p95, fix the slowest endpoint. Write the README you would want to inherit.

## Where to go next

TypeScript over code you already understand · queues (BullMQ, SQS) for work that outlives a request · WebSockets and server-sent events · the official docs, which are genuinely well written — start with `node:stream`.
