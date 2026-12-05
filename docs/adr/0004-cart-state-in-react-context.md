# ADR-0004: Hold cart state in React Context

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The cart is read and changed by components in different parts of the page tree: the navbar badge, the cart dialog, the quantity dialog on each food card. The cart is only needed in the browser. The project has no state library in `Restaurant Website/foodio/package.json`.

## Decision
We keep the cart in `CartProvider` in `Restaurant Website/foodio/components/CartContext.tsx`. The provider wraps the whole app in `Restaurant Website/foodio/app/layout.tsx`. Components read the cart with the `useCart` hook.

## Alternatives Considered
### Alternative 1: A state library such as Redux Toolkit or Zustand
- **Pros**: Tools for devtools, selectors and middleware.
- **Cons**: One more dependency. More concepts to learn for a small cart.
- **Why not**: Not in the dependency list. The cart is small. (inferred)

### Alternative 2: Browser storage (localStorage)
- **Pros**: The cart survives a page reload.
- **Cons**: Needs sync code and checks for server rendering.
- **Why not**: Not used in the code. The cart resets on reload. Reason not recorded. (inferred)

## Consequences
### Positive
- One place holds cart rules: add (with merge by name), remove, change quantity (minimum 1), clear, totals.
- The hook throws a clear error when it is used outside the provider.

### Negative
- The cart is lost on reload.
- Cart items are keyed by name, so two items with the same name cannot differ by option.

### Risks
- A future persistence change must keep the same hook API, or every consumer changes.
