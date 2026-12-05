---
status: accepted
date: 2026-03-15
decision-makers: project maintainers
---

# Keep the mini-projects independent

## Context and Problem Statement

The repository holds three projects with different needs: a static login page with a CommonJS Express server, a Next.js site, and an ES module Express server. Should they share one package, one build or one server?

## Decision Drivers

* The projects use different module systems (CommonJS and ES modules) and different frameworks
* Each project should run with its own commands
* A broken project should not block the others

## Considered Options

* Each project keeps its own `package.json`, lock file and commands, with no root package
* npm workspaces in one root package
* One Express server for all examples

## Decision Outcome

Chosen option: "Each project keeps its own `package.json`, lock file and commands", because the three projects differ in module system and framework, and each one runs with its own commands (`README.md`, "How to Use"). The projects are `LogIn Page`, `Restaurant Website/foodio` and `VPS Production/Server`. No workspace or shared build runs at the root.

### Consequences

* Good, because each project runs with its own commands and a broken project does not block the others.
* Bad, because setup code is repeated. Both Express servers have the same `cors()` and `express.json()` lines.
* Bad, because the module systems differ (CommonJS in `LogIn Page/backend/server.js`, ES modules in `VPS Production/Server/index.js`). Developers must check which one a file uses.
* Bad, because each project has its own dependency versions, so security updates must be repeated in each one.

### Confirmation

The root has no `package.json`. Each project folder has its own `package.json` and lock file (`LogIn Page/package.json`, `Restaurant Website/foodio/package.json`, `VPS Production/Server/package.json`). The root `CLAUDE.md` says the projects are independent.

## Pros and Cons of the Options

### npm workspaces in one root package

* Good, because one install command covers all projects, and shared tooling is possible.
* Bad, because the projects use different module systems and frameworks, so shared settings would need extra work (inferred).

### One Express server for all examples

* Good, because CORS and JSON setup would live in one place.
* Bad, because it mixes unrelated examples, and Next.js cannot run inside it (inferred).
* Neutral, because it was not chosen. The reason is not recorded.

## More Information

Backfilled on 2026-12-05 and converted to MADR on 2026-12-06. Evidence: `LogIn Page/package.json` (first added 2025-08-05), `Restaurant Website/foodio/package.json` and `VPS Production/Server/package.json` (both first added 2026-03-15, commit `277b45a`), `ARCHITECTURE.md` section 1. The date is 2026-03-15 because the first git evidence of more than one independent project is that commit. The original reasoning was not recorded. Points marked (inferred) are reconstructed.
