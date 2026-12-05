---
status: accepted
date: 2026-03-15
decision-makers: project maintainers
---

# Use Next.js App Router with React and TypeScript for Foodio

## Context and Problem Statement

Foodio needs several pages (home, food menu, my orders, sign-in, admin) that share a navbar, a footer and a cart. The project is typed: its `package.json` lists TypeScript and React types, and its `tsconfig.json` sets `strict`. Which framework and language should the site use?

## Decision Drivers

* Several pages that share one layout, navbar, footer and cart
* Typed code (TypeScript in strict mode)
* Image and font handling without extra setup

## Considered Options

* Next.js 16 with the App Router, React 19 and TypeScript
* Plain HTML, CSS and JavaScript
* Vite with a React single-page app

## Decision Outcome

Chosen option: "Next.js 16 with the App Router, React 19 and TypeScript", because it gives file-based routes and a shared root layout, and the project's README names Next.js. Each route is a folder under `Restaurant Website/foodio/app` with a `page.tsx` file, and the shared layout is `Restaurant Website/foodio/app/layout.tsx`.

### Consequences

* Good, because file-based routes and a shared root layout remove the need to copy navbar and footer into each page.
* Good, because `next/image` and `next/font/google` handle images and fonts (`Restaurant Website/foodio/next.config.ts`, `Restaurant Website/foodio/app/layout.tsx`).
* Good, because type checks run during the build (inferred from standard `next build` behaviour).
* Bad, because a build step is needed before `npm start`.
* Bad, because Next.js version updates may change APIs. `Restaurant Website/foodio/next.config.ts` already uses newer options such as `turbopack.root`.

### Confirmation

`Restaurant Website/foodio/package.json` depends on `next` 16 and `react` 19, and `Restaurant Website/foodio/tsconfig.json` sets `"strict": true`. Every Foodio route is a `page.tsx` under `app/`. Running `npm run build` in `Restaurant Website/foodio` checks the build (not run for this record).

## Pros and Cons of the Options

### Plain HTML, CSS and JavaScript

* Good, because there is no build step. The LogIn Page uses this style.
* Bad, because the shared navbar and footer must be copied into each page.
* Bad, because there is no typed data (inferred).

### Vite with a React single-page app

* Good, because the setup and build are simpler (inferred).
* Bad, because routing, layouts, image and font handling must be added by hand (inferred).

## More Information

Backfilled on 2026-12-05 and converted to MADR on 2026-12-06. Evidence: `Restaurant Website/foodio/package.json` (first added in commit `277b45a`, 2026-03-15), `Restaurant Website/foodio/app/layout.tsx`, `Restaurant Website/foodio/next.config.ts`, `Restaurant Website/foodio/tsconfig.json`. The original reasoning was not recorded. Points marked (inferred) are reconstructed. The Node.js version in the top-level `README.md` (Node.js 18 or higher) may be too old for Next.js 16; see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R13.
