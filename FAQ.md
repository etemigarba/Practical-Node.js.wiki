# FAQ

**Do I need to know TypeScript?**
No. The course is JavaScript throughout. TypeScript is a "where to go next" item — add it over code you already understand, not while learning the runtime.

**CommonJS or ESM?**
Write ESM. Recognise CommonJS, because most tutorials online and plenty of older code still use it. Do not mix them in one project.

**Why is my `require` failing in this repository?**
`package.json` sets `"type": "module"`, so every `.js` file is ESM. Use `import`. The one deliberate exception is `01-event-loop-order.cjs`, which is CommonJS so it reproduces slide 23 exactly.

**Express, Fastify or Hono?**
Express for learning — the largest body of examples and the most transferable concepts. Fastify is faster and schema-first; Hono targets edge runtimes. The middleware model is the same idea in all three.

**Do I have to install Postgres to do the exercises?**
No. `DB_DRIVER=memory` is the default and the whole test suite runs without a database. Switch to Postgres via Docker when you get to slide 16; the code above the repository layer does not change.

**Is the memory driver a mock?**
No. It is a second real implementation of the same repository contract, and CI runs the identical test suite against both drivers. A mock would agree with whatever you assert; this one has to actually behave like a database.

**Why argon2 rather than bcrypt?**
Either is fine — slide 19 names both. argon2 is the more modern choice and won the Password Hashing Competition. What matters is that you never store or compare a plaintext password.

**Why did my request hang forever?**
A middleware neither responded nor called `next()`. That is the single most common Express bug; see `examples/02-middleware-pipeline.js`.

**Why do I get 401 instead of 404 for a mistyped `/v1` path?**
Deliberate. `authenticate` is mounted on the whole notes namespace, so it runs before routing and will not confirm which paths exist to an unauthenticated caller.

**`nextTick` before or after promises?**
Before — everywhere except the top level of an ES module, where the module body is already inside a promise job. Run `01b-event-loop-caveats.js`.

**When should I use `cluster`?**
Later than you think. If the work is I/O-bound, Node is already concurrent. Profile first; the answer is usually a missing index.

**Can I use this material for my own course?**
Yes, without asking. MIT licensed, and explicitly no permission required for adoption, editing, refactoring or teaching. Attribution is appreciated, not required.

**Something in the repository is broken.**
Open an issue or a pull request. `docs/troubleshooting.md` covers the common cases first.
