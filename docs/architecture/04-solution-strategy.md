# 4. Solution strategy

Each row names a key choice, the reason visible in the code, and the ADR that records it.

| Area | Choice | Reason (visible or inferred) | ADR |
|------|--------|------------------------------|-----|
| Foodio framework | Next.js 16 App Router with React 19 and TypeScript | Multiple pages with shared layout; typed code; `Restaurant Website/foodio/package.json` | [ADR-0002](../adr/0002-nextjs-app-router-for-foodio.md) |
| Data | Static TypeScript arrays, no database and no API | Sample content only; `Restaurant Website/foodio/data` | [ADR-0003](../adr/0003-static-data-in-typescript-modules.md) |
| Cart state | React Context with a provider in the root layout | Cart is read by several components far apart in the tree | [ADR-0004](../adr/0004-cart-state-in-react-context.md) |
| Repository layout | Three independent projects, each with its own `package.json` | Learning repository; no shared tooling | [ADR-0005](../adr/0005-independent-mini-projects.md) |
| Styling | Tailwind CSS 4 with theme colours in `Restaurant Website/foodio/app/globals.css` | Utility classes and a small set of named colours (`Restaurant Website/CLAUDE.md`) | Not recorded (small choice) |
| Animation | Framer Motion for entry and hover effects | Used in cards, modals and sections | Not recorded (small choice) |
| Backend | Express 5 for the LogIn and VPS projects | Minimal HTTP servers with CORS and JSON middleware | Not recorded (covered by ADR-0005) |
| Recording decisions | Markdown ADRs in `docs/adr` | Format from the ECC architecture-decision-records approach | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

Quality goals are met as follows. Maintainability comes from TypeScript strict mode and the `@/` alias. Usability comes from responsive Tailwind classes. Runnability comes from one `package.json` per project. See [section 10](10-quality-requirements.md).
