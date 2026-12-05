# ADR-0002: Use Next.js App Router with React and TypeScript for Foodio

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Foodio needs several pages (home, food menu, my orders, sign-in, admin) that share a navbar, a footer and a cart. The project is typed: its `package.json` lists TypeScript 5.9 and React types, and its `tsconfig.json` sets `strict`. The root `README.md` describes it as "built with Next.js".

## Decision
We build the Foodio site with Next.js 16 and the App Router, React 19 and TypeScript. Each route is a folder under `Restaurant Website/foodio/app` with a `page.tsx` file. The shared layout is `Restaurant Website/foodio/app/layout.tsx`.

## Alternatives Considered
### Alternative 1: Plain HTML, CSS and JavaScript
- **Pros**: No build step. The LogIn Page uses this style.
- **Cons**: Shared navbar and footer must be copied into each page. No typed data.
- **Why not**: The Foodio code shares components across pages and uses typed data. (inferred)

### Alternative 2: Vite with a React single-page app
- **Pros**: Simpler setup and build. Fewer framework rules.
- **Cons**: Routing, layouts and image and font handling must be added by hand.
- **Why not**: The repository chose Next.js, and the README names it. The reason is not written down. (inferred)

## Consequences
### Positive
- File-based routes and a shared root layout.
- `next/image` and `next/font/google` are used for images and fonts.
- Type checks run during the build (inferred from standard `next build` behaviour).

### Negative
- A build step is needed before `npm start`.
- Next.js version updates may change APIs. `Restaurant Website/foodio/next.config.ts` uses newer options.

### Risks
- The Node.js version in `README.md` may be too old for Next.js 16 (see R13 in [section 11](../architecture/11-risks-and-technical-debt.md)).
