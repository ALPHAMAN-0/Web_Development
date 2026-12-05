---
status: accepted
date: 2026-03-15
decision-makers: project maintainers
---

# Hold cart state in React Context

## Context and Problem Statement

The cart is read and changed by components in different parts of the page tree: the navbar badge, the cart dialog and the quantity dialog on each food card. The cart is only needed in the browser. How should the cart state be shared between these components?

## Decision Drivers

* Several components far apart in the tree read and change the cart
* No new dependency for a small amount of state
* Clear rules in one place

## Considered Options

* React Context with a provider in the root layout
* A state library such as Redux Toolkit or Zustand
* Browser storage (localStorage)

## Decision Outcome

Chosen option: "React Context with a provider in the root layout", because the cart is small, the project has no state library, and Context gives every component the same cart without passing props. The provider `CartProvider` in `Restaurant Website/foodio/components/CartContext.tsx` wraps the whole app in `Restaurant Website/foodio/app/layout.tsx`. Components read the cart with the `useCart` hook.

### Consequences

* Good, because one place holds the cart rules: add (merging quantities by name), remove, change quantity (values below 1 are ignored), clear and totals.
* Good, because the `useCart` hook throws a clear error when it is used outside the provider.
* Bad, because the cart is lost on reload.
* Bad, because cart items are keyed by name, so two items with the same name cannot differ by option.

### Confirmation

`Restaurant Website/foodio/components/CartContext.tsx` is the only file that changes cart state, and the components call `useCart`. A future persistence change must keep the same hook API, or every consumer changes (see [arc42 section 8](../02-arc42/08-crosscutting-concepts.md)).

## Pros and Cons of the Options

### A state library such as Redux Toolkit or Zustand

* Good, because it has devtools, selectors and middleware.
* Bad, because it adds a dependency and more concepts for a small cart (inferred).

### Browser storage (localStorage)

* Good, because the cart would survive a page reload.
* Bad, because it needs sync code and checks for server rendering (inferred).
* Neutral, because it is not used in the code. The reason for not using it is not recorded.

## More Information

Backfilled on 2026-12-05 and converted to MADR on 2026-12-06. Evidence: `Restaurant Website/foodio/components/CartContext.tsx` (first added in commit `277b45a`, 2026-03-15), `Restaurant Website/foodio/app/layout.tsx`, `Restaurant Website/foodio/package.json` (no state library listed). The original reasoning was not recorded. Points marked (inferred) are reconstructed. Persistence is open; see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R7.
