# ADR-0005: Keep the mini-projects independent

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository holds three projects with different needs: a static login page with a CommonJS Express server, a Next.js site, and an ES module Express server. Each has its own `package.json` and lock file. The root has no `package.json`. The root notes say "no shared build tooling between the three projects" (`ARCHITECTURE.md`).

## Decision
Each project keeps its own `package.json`, lock file and commands. The projects are `LogIn Page`, `Restaurant Website/foodio` and `VPS Production/Server`. No workspace or shared build runs at the root.

## Alternatives Considered
### Alternative 1: npm workspaces in one root package
- **Pros**: One install command. Shared tooling is possible.
- **Cons**: The three projects use different module systems and frameworks. Shared settings would need extra work.
- **Why not**: Not needed for separate exercises. (inferred)

### Alternative 2: One Express server for all examples
- **Pros**: One place for CORS and JSON setup.
- **Cons**: Mixes unrelated examples. Next.js cannot run inside it.
- **Why not**: Not chosen. Reason not recorded. (inferred)

## Consequences
### Positive
- Each project runs with its own commands (`README.md`, "How to Use").
- A broken project does not block the others.

### Negative
- Setup code is repeated. Both Express servers have the same `cors()` and `express.json()` lines.
- The module systems differ (CommonJS in `LogIn Page/backend/server.js`, ES modules in `VPS Production/Server/index.js`). Developers must check which one a file uses.

### Risks
- Each project has its own dependency versions, so security updates must be repeated in each one.
