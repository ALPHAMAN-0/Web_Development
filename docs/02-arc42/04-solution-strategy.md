# 4. Solution strategy

Each row names a key choice, the reason visible in the code, and the ADR that records it.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Foodio needs several pages that share a layout, navbar, footer and cart | Next.js 16 App Router with React 19 and TypeScript strict | [ADR-0002](../04-adr/0002-nextjs-app-router-for-foodio.md) |
| Sample data with no setup | Typed arrays in `Restaurant Website/foodio/data`. No database and no API | [ADR-0003](../04-adr/0003-static-data-in-typescript-modules.md) |
| The cart is read and changed in several places | React Context (`CartProvider`) in the root layout, read with `useCart` | [ADR-0004](../04-adr/0004-cart-state-in-react-context.md) |
| Three projects with different module systems | Each project has its own `package.json`, lock file and commands. No root package | [ADR-0005](../04-adr/0005-independent-mini-projects.md) |
| Record why decisions were made | Markdown ADRs in MADR format in `docs/04-adr` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Styling | Tailwind CSS 4 with theme colours in `@theme` in `Restaurant Website/foodio/app/globals.css` | Not recorded (small choice) |
| Animation | Framer Motion for entry and hover effects in cards, modals and sections | Not recorded (small choice) |
| Minimal backends | Express 5 with `cors()` and `express.json()` for the LogIn and VPS servers | Not recorded (covered by [ADR-0005](../04-adr/0005-independent-mini-projects.md)) |
| Runnable by a learner | One `package.json` per project and `README.md` commands | [ADR-0005](../04-adr/0005-independent-mini-projects.md) |

## How the quality goals are met

- **Maintainability (typed code):** TypeScript strict mode and the `@/` alias in `Restaurant Website/foodio/tsconfig.json`.
- **Usability on phones and desktops:** responsive Tailwind classes such as `md:` in `Restaurant Website/foodio/components/Navbar.tsx`.
- **Runnability:** one `package.json` per project. See [section 7](07-deployment-view.md).

Top-level decomposition: four projects with no shared code. Inside Foodio: a client-side cart, server-rendered pages from Next.js, and static data. Deployment: no deployment approach is in the repository. Each project runs locally with its own commands. See [section 7](07-deployment-view.md).

**Evidence:** `Restaurant Website/foodio/package.json`, `Restaurant Website/foodio/tsconfig.json`, `Restaurant Website/foodio/app/globals.css`, `Restaurant Website/foodio/components/CartContext.tsx`, `Restaurant Website/foodio/app/layout.tsx`, `README.md`.
