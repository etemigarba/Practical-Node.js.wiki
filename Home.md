# Node.js: Zero to Production

Course wiki for the practical Node.js course by **Prof. Etemi Joshua Garba**, 2026.

One runtime, three parts. Everything needed to build a real service and put it in front of users. The only prerequisite is basic JavaScript.

## Course structure

| Part | Slides | Focus | Ends with |
|---|---|---|---|
| [Part 1 — Absolute Beginners](Part-1-Absolute-Beginners) | 3–11 | Running JavaScript outside the browser | A note-taking CLI |
| [Part 2 — Intermediate](Part-2-Intermediate) | 12–21 | Building an API worth handing over | The Notes API |
| [Part 3 — Advanced](Part-3-Advanced) | 22–29 | The runtime, and surviving production | Shipping the capstone |

Each part ends with something the student builds and runs. The concepts only stick once something runs.

## Other pages

- [FAQ](FAQ) — the questions that come up every cohort
- [Glossary](Glossary) — terms used across the deck
- [Instructor Guide](Instructor-Guide) — pacing, demos, assessment

## Repository

The companion code is in this repository. `SLIDE-TO-CODE.md` maps all 29 slides to their files; `docs/setup.md` gets a machine ready.

```bash
git clone <repository-url>
cd nodejs-zero-to-production
node src/part1-beginner/01-runtime-check.js     # Part 1 needs nothing installed
npm ci && npm test                              # Parts 2 and 3
```

## Licence

MIT, © 2026 Prof. Etemi Joshua Garba. No permission is required to adopt, edit, refactor or teach from this material.
