# ADR-0003: Keep Foodio data static in TypeScript modules

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
All Foodio menu items, categories and orders come from two TypeScript modules: `Restaurant Website/foodio/data/menuItems.ts` and `Restaurant Website/foodio/data/orders.ts`. The admin pages edit copies of this data in React state. Nothing is saved. The project notes say that there is no backend. The LogIn project lists `mysql2` in its `package.json`, but no code uses it.

## Decision
We keep Foodio data as typed arrays in `Restaurant Website/foodio/data`. There is no database and no API in the Foodio project.

## Alternatives Considered
### Alternative 1: Database with API routes
- **Pros**: Data survives reloads. Several users can share it.
- **Cons**: Needs a database, credentials and an API layer. Each needs setup and secrets handling.
- **Why not**: Not built yet. The unused `mysql2` dependency suggests a database was considered. (inferred)

### Alternative 2: JSON files read at run time
- **Pros**: Easy to edit by hand. No database.
- **Cons**: Writes from the admin pages need a server route. Concurrent edits are not handled.
- **Why not**: Not chosen in the code. Reason not recorded. (inferred)

## Consequences
### Positive
- No setup, no secrets, and the sample data is easy to read.
- Types are shared between data and components.

### Negative
- Admin edits and order changes are lost on reload.
- No real customers, payments or orders can be handled.

### Risks
- Sample data may be mistaken for real data. The LogIn and sign-in screens look like production forms. See R7 and R9 in [section 11](../architecture/11-risks-and-technical-debt.md).
