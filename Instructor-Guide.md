# Instructor guide

Notes for teaching *Node.js: Zero to Production*. The deck is code-first: explanations are brief and the code is the teaching surface. Resist the urge to add theory.

## Pacing

| Part | Contact hours | Exercise | Total |
|---|---|---|---|
| 1 — Absolute Beginners | 4–5 | 1.5–2 (CLI) | ~7 |
| 2 — Intermediate | 8–10 | 6–8 (Notes API) | ~17 |
| 3 — Advanced | 6–8 | 6–10 (capstone) | ~16 |

Roughly 40 hours over 10–12 weeks at 3–4 hours a week. Part 2 is the longest and should not be compressed — everything in it reappears in the capstone.

## Live demos worth doing

| Slide | Demo | Why it lands |
|---|---|---|
| 4 | `01-runtime-check.js` — `typeof window` is `undefined` | Kills the "Node is browser JavaScript" idea immediately |
| 9 | `07-async-await.js` — 300 ms vs 100 ms | `Promise.all` becomes obvious rather than abstract |
| 10 | Write the `node:http` server live, then `curl` it | Demystifies Express before they ever see it |
| 14 | Delete a `next()` and watch the request hang | The bug they will all write, seen once |
| 16 | `examples/03-postgres.js` — injection string passed as a parameter | Makes `$1` memorable |
| 23 | Ask for predictions **before** running the ordering snippet | The disagreement is the lesson |
| 23 | `02-blocking-demo.js` — 400 ms of lag, measured | "Blocking is contagious" stops being a slogan |
| 24 | `03-stream-pipeline.js` — flat heap on 500k rows | Streams justify themselves |
| 25 | `04-worker-threads/main.js` — blocking vs workers | Shows workers are for CPU, not I/O |
| 28 | `npm start`, then `kill -TERM` | Graceful shutdown made concrete |

## Where students get stuck

**Part 1.** `process.argv` indexing (real arguments start at index 2). Relative paths breaking when the CLI runs from another directory. Forgetting the file extension in ESM imports. Mixing `require` and `import` in one project.

**Part 2.** Middleware ordering — validation before body parsing, then puzzlement. Forgetting `await` and getting a `Promise` in the response. Putting SQL in a route handler. Returning the password hash in a user object. Testing the mock rather than the behaviour.

**Part 3.** Believing `cluster` fixes a slow query. Assuming `worker_threads` help with I/O. Using `.pipe()` and losing errors silently. Optimising the wrong thing because they never measured.

## Slide 23, a warning

Do not run the ordering snippet from an `.mjs` file in front of the class unless you intend to teach the caveat — at ES module top level, `promise` prints before `nextTick` and the slide appears wrong. Use `01-event-loop-order.cjs`, then show `01b-event-loop-caveats.js` deliberately. Advanced cohorts find this genuinely interesting; beginners find it confusing if it arrives by accident.

## Assessment

A suggested weighting consistent with the deck's three-part structure:

| Component | Weight | Judged on |
|---|---|---|
| Part 1 exercise — note-taking CLI | 20% | Correctness, built-ins only, polite failure, exit codes |
| Part 2 exercise — Notes API | 20% | CRUD, validation, ownership, error shape, tests |
| Part 3 participation and exercises | 20% | Profiling evidence, streaming and worker use |
| Capstone — ship it | 40% | Deployed and working, load-test evidence, README quality |

Marking the Notes API — a workable rubric:

- Correctness (30): CRUD works, status codes right, pagination present
- Security (25): parameterised queries, hashed passwords, ownership enforced, no secrets committed
- Structure (20): no SQL in routes, one error handler, config validated at boot
- Tests (15): the six required cases, testing behaviour rather than wiring
- Documentation (10): a README someone else could follow

## Review focus

In code review, ask for these four before anything else. They catch most of what matters:

1. Show me where an invalid body is rejected.
2. Show me where User A is prevented from reading User B's data.
3. Show me what a 500 returns to the client.
4. Show me what happens on `SIGTERM`.

## Adapting the material

MIT licensed, no permission required. Common adaptations: swapping Postgres for MySQL (only the repository layer changes), replacing Express with Fastify (the middleware concepts transfer directly), or localising the examples — names, currencies and domains in the sample data are the obvious place to start.
