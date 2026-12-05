# 9. Architecture decisions

The decisions are recorded as ADRs in the [ADR folder](../04-adr/README.md). This table links each one.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-nextjs-app-router-for-foodio.md) | Use Next.js App Router with React and TypeScript for Foodio | accepted | 2026-03-15 |
| [0003](../04-adr/0003-static-data-in-typescript-modules.md) | Keep Foodio data static in TypeScript modules | accepted | 2026-03-15 |
| [0004](../04-adr/0004-cart-state-in-react-context.md) | Hold cart state in React Context | accepted | 2026-03-15 |
| [0005](../04-adr/0005-independent-mini-projects.md) | Keep the mini-projects independent | accepted | 2026-03-15 |

New decisions get a new ADR. An accepted ADR is never rewritten. It is superseded by a new ADR, and the old one is marked as superseded. ADR-0002 to ADR-0005 are backfilled from the code, and their dates are the first git evidence of each decision.

**Evidence:** `docs/04-adr/README.md`, `docs/04-adr/`.
