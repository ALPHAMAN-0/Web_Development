# 2. Architecture constraints

The constraints below come from the manifests and the source files. Versions are the ranges in each `package.json`.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Node.js and npm are needed to run any project. The README says Node.js 18 or higher. | `README.md` "Prerequisites". The Next.js version may need a newer Node.js (see [R13](11-risks-and-technical-debt.md)) |
| Foodio uses Next.js 16 (App Router), React 19, TypeScript 5.9 and Tailwind CSS 4 | `Restaurant Website/foodio/package.json` (`next` ^16.1.6, `react` ^19.2.4, `typescript` ^5.9.3, `tailwindcss` ^4.2.1) |
| Foodio uses Framer Motion for animation and Lucide for icons | `Restaurant Website/foodio/package.json` (`framer-motion` ^12.36.0, `lucide-react` ^0.577.0) |
| The LogIn Server is CommonJS (`require`) | `LogIn Page/backend/server.js`; `LogIn Page/package.json` has no `"type"` field |
| The VPS Production Server is an ES module | `VPS Production/Server/package.json` (`"type": "module"`) |
| Both Express servers use Express 5 | `LogIn Page/package.json` (`express` ^5.1.0), `VPS Production/Server/package.json` (`express` ^5.2.1) |
| The LogIn project lists `mysql2`, but no code imports it. No database is used anywhere | `LogIn Page/package.json`, `LogIn Page/backend/server.js` |
| Foodio data is static, in TypeScript modules | `Restaurant Website/foodio/data/menuItems.ts`, `Restaurant Website/foodio/data/orders.ts` |
| The LogIn Server listens on a fixed port 3001 | `LogIn Page/backend/server.js` |
| The VPS server reads its port from the `PORT` environment variable | `VPS Production/Server/index.js` |
| Fonts come from Google through `next/font/google` (Playfair Display, Inter) | `Restaurant Website/foodio/app/layout.tsx` |
| Remote images are allowed only from `images.unsplash.com`. No data file uses a remote image URL | `Restaurant Website/foodio/next.config.ts`, `Restaurant Website/foodio/data/menuItems.ts` |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Three root-level notes describe the projects, and there is no shared build tooling and no root `package.json` | `ARCHITECTURE.md` section 1, `CLAUDE.md`. See [ADR-0005](../04-adr/0005-independent-mini-projects.md) |
| Learning repository with a 100-day plan | `README.md` "Learning Phases" |
| No CI workflow and no test suite. The `test` script in `LogIn Page/package.json` is a placeholder that exits with an error. The Foodio project defines no `test` script | Repository file list; `LogIn Page/package.json` |

## Conventions

| Convention | Where it is seen |
|------------|------------------|
| Foodio routes are folders under `Restaurant Website/foodio/app` with a `page.tsx` file | `Restaurant Website/foodio/app/food-menu/page.tsx`, `Restaurant Website/foodio/app/admin/orders/page.tsx` |
| Foodio components import with the `@/` alias | `Restaurant Website/foodio/app/page.tsx`, `Restaurant Website/foodio/tsconfig.json` |
| Client components start with `"use client"`. The footer is a server component | `Restaurant Website/foodio/components/Navbar.tsx`, `Restaurant Website/foodio/components/Footer.tsx` |
| Both Express servers use `cors()` and `express.json()`, then a `GET /` route | `LogIn Page/backend/server.js`, `VPS Production/Server/index.js` |
| Do not mix CommonJS and ES module syntax in one project | `CLAUDE.md`, `Restaurant Website/CLAUDE.md` |

**Evidence:** `README.md`, `CLAUDE.md`, `ARCHITECTURE.md`, `LogIn Page/package.json`, `VPS Production/Server/package.json`, `Restaurant Website/foodio/package.json`, `Restaurant Website/foodio/tsconfig.json`, `Restaurant Website/foodio/next.config.ts`.
