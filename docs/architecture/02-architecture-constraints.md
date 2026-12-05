# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Node.js 18 or higher and npm are required | `README.md` "Prerequisites" |
| Foodio uses Next.js 16 (App Router), React 19, TypeScript 5.9 and Tailwind CSS 4 | `Restaurant Website/foodio/package.json` |
| Foodio uses Framer Motion for animation and Lucide for icons | `Restaurant Website/foodio/package.json` |
| LogIn Page backend is CommonJS (`require`) | `LogIn Page/backend/server.js` |
| VPS Production Server is an ES module (`"type": "module"`) | `VPS Production/Server/package.json` |
| No database is used anywhere in the code. The LogIn project lists `mysql2` but never imports it. | `LogIn Page/package.json`, `LogIn Page/backend/server.js` |
| Foodio data is static, held in TypeScript modules | `Restaurant Website/foodio/data/menuItems.ts`, `Restaurant Website/foodio/data/orders.ts` |
| The LogIn server listens on a fixed port 3001 | `LogIn Page/backend/server.js` |
| The VPS server reads its port from the `PORT` environment variable | `VPS Production/Server/index.js` |
| Fonts come from Google through `next/font/google` (Playfair Display, Inter) | `Restaurant Website/foodio/app/layout.tsx` |
| Remote images are allowed only from `images.unsplash.com` | `Restaurant Website/foodio/next.config.ts` |

## Organisational constraints

| Constraint | Source |
|------------|--------|
| Three independent projects, no shared build tooling and no root `package.json` | `ARCHITECTURE.md` section 1, `Restaurant Website/CLAUDE.md` |
| Learning repository with a 100-day plan | `README.md` "Learning Phases" |
| No CI workflow, no test suite (the `test` scripts are placeholders) | Repository file list; `LogIn Page/package.json` |

## Conventions

| Convention | Where it is seen |
|------------|------------------|
| Foodio routes are folders under `Restaurant Website/foodio/app` with a `page.tsx` file | `Restaurant Website/foodio/app/food-menu/page.tsx`, `Restaurant Website/foodio/app/admin/orders/page.tsx` |
| Foodio components import with the `@/` alias | `Restaurant Website/foodio/app/page.tsx` |
| Client components start with `"use client"`. The footer is a server component. | `Restaurant Website/foodio/components/Navbar.tsx`, `Restaurant Website/foodio/components/Footer.tsx` |
| Both Express servers use `cors()` and `express.json()`, then a `GET /` route | `LogIn Page/backend/server.js`, `VPS Production/Server/index.js` |
| Do not mix CommonJS and ES module syntax inside one project | `Restaurant Website/CLAUDE.md`, `CLAUDE.md` |
