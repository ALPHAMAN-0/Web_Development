---
status: accepted
date: 2026-03-15
decision-makers: project maintainers
---

# Keep Foodio data static in TypeScript modules

## Context and Problem Statement

Foodio shows menu items, categories and orders. The data comes from two TypeScript modules, `Restaurant Website/foodio/data/menuItems.ts` and `Restaurant Website/foodio/data/orders.ts`. The admin pages edit copies of this data in React state, and nothing is saved. Where should the Foodio data live?

## Decision Drivers

* A learning project with sample content only
* No setup, no credentials and no secrets to handle
* Types shared between data and components

## Considered Options

* Typed arrays in TypeScript modules under `Restaurant Website/foodio/data`
* A database with API routes
* JSON files read at run time

## Decision Outcome

Chosen option: "Typed arrays in TypeScript modules under `Restaurant Website/foodio/data`", because the content is sample data and needs no setup. There is no database and no API in the Foodio project.

### Consequences

* Good, because there is no setup and no secrets, and the sample data is easy to read.
* Good, because types are shared between the data and the components (`OrderStatus` and the item interfaces).
* Bad, because admin edits and order status changes are lost on reload.
* Bad, because no real customers, payments or orders can be handled.

### Confirmation

Foodio has no database driver and no API route. The data modules are the only source of menu items and orders (`Restaurant Website/foodio/data`). A change that adds persistence needs a new ADR (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R7).

## Pros and Cons of the Options

### Database with API routes

* Good, because data survives reloads and several users can share it.
* Bad, because it needs a database, credentials and an API layer, each with setup and secrets handling.
* Neutral, because it was not built. The unused `mysql2` dependency in `LogIn Page/package.json` suggests a database was once considered (inferred).

### JSON files read at run time

* Good, because the files are easy to edit by hand and need no database.
* Bad, because writes from the admin pages need a server route, and concurrent edits are not handled (inferred).

## More Information

Backfilled on 2026-12-05 and converted to MADR on 2026-12-06. Evidence: `Restaurant Website/foodio/data/menuItems.ts` and `Restaurant Website/foodio/data/orders.ts` (both first added in commit `277b45a`, 2026-03-15), `LogIn Page/package.json` (`mysql2` listed, never imported by `LogIn Page/backend/server.js`). The original reasoning was not recorded. Points marked (inferred) are reconstructed. Sample data may look like real data. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R7 and R9.
