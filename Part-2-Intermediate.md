# Part 2 — Intermediate

Slides 12–21. The longest part; everything here goes into the capstone.

## Express (slide 13)

Data arrives in three places: `req.params` from the path, `req.query` from the query string, `req.body` from JSON.

Express 5 forwards rejected promises to the error handler; version 4 silently hung. Keep handlers thin — validate, call a function that knows the domain, respond. No SQL in routes.

Alternatives worth knowing: Fastify (faster, schema-first), Hono (edge-friendly).

## Middleware (slide 14)

A request is a pipeline, and **order is behaviour**:

```
request → express.json() → authenticate → route handler → error handler
```

Every middleware has the same three-argument shape. Either respond or call `next()`; doing neither leaves the client waiting until it times out. The error handler is the one with four arguments, and it goes last.

## REST (slide 15)

| Method & path | Does | Returns |
|---|---|---|
| `GET /notes` | list, paginated | 200 + array |
| `POST /notes` | create one | 201 + the new object |
| `GET /notes/:id` | fetch one | 200, or 404 |
| `PATCH /notes/:id` | partial update | 200, or 404 |
| `DELETE /notes/:id` | remove | 204, no body |

Nouns, never verbs — the method is the verb. Status codes are the contract: 400 malformed, 401 unauthenticated, 403 forbidden, 404 missing, 409 conflict, 422 invalid. Version the base path before the first external consumer, and take `?limit=` plus a cursor from day one.

## Databases (slide 16)

Postgres unless the data is genuinely document-shaped. Always a connection pool; always parameterised queries — `$1`, never string concatenation, which is how SQL injection happens. Migrations in version control. Add an index before optimising anything else, and measure with `EXPLAIN ANALYZE`.

ORMs are optional. Understanding the SQL underneath is not.

## Configuration (slide 17)

Parse and validate the environment once, at boot, with zod. A missing secret should crash at startup, not at 3am on one endpoint. Nothing secret in git — `.env` stays local, `.env.example` is committed with blank values. Import a typed config object; never read `process.env` scattered through the codebase.

Node 20+ reads `--env-file`, so `dotenv` is no longer required.

## Errors (slide 18)

Two kinds of failure. **Expected** — bad input, a missing record: handle it, return a 4xx, tell the client what went wrong. **Unexpected** — a bug: log it, return 500, and say nothing else. Stack traces, SQL text and driver messages are not for clients.

Throw from anywhere; one handler catches everything. On `unhandledRejection`, log and exit — a process in an unknown state should not limp on.

## Auth (slide 19)

1. `POST /login` over HTTPS
2. Verify with `argon2.verify(stored, password)` — never compare plaintext
3. Sign a short token (15 minutes) with the user id and nothing sensitive
4. The client returns it as `Authorization: Bearer <token>`
5. Middleware verifies: valid attaches `req.user`, invalid gives 401

A JWT is signed, not encrypted — anyone can read the payload. Refresh tokens belong in `httpOnly`, `Secure` cookies. Sessions are a perfectly good alternative and easier to revoke.

## Testing (slide 20)

`node:test` and `node:assert` ship with Node. Integration tests pay best: one test through the real route catches more than ten unit tests of helpers. Assert on status codes and bodies, not on which function was called. Use a real database — a throwaway Postgres in Docker beats a mock that agrees with you.

## Exercise (slide 21)

The Notes API: full CRUD on Postgres with migrations, zod validation at the edge, JWT auth with per-owner scoping, one error handler, pino logs with a request id, and six integration tests.

Done when a fresh clone works end to end, an invalid body never reaches the database, User A cannot read User B's notes, `npm test` passes with no open handles, and the README explains setup in five lines.
