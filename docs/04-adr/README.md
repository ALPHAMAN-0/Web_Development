# Architecture Decision Records

This folder records the significant technical decisions of the Web_Development repository in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-nextjs-app-router-for-foodio.md) | Use Next.js App Router with React and TypeScript for Foodio | accepted | 2026-03-15 |
| [0003](0003-static-data-in-typescript-modules.md) | Keep Foodio data static in TypeScript modules | accepted | 2026-03-15 |
| [0004](0004-cart-state-in-react-context.md) | Hold cart state in React Context | accepted | 2026-03-15 |
| [0005](0005-independent-mini-projects.md) | Keep the mini-projects independent | accepted | 2026-03-15 |

ADR-0002 to ADR-0005 were reconstructed from the code on 2026-12-05 and converted to MADR on 2026-12-06. Each file's "More Information" section lists its evidence. The original reasoning was not recorded for those decisions. Points marked (inferred) are reconstructed.

Rules: never rewrite an accepted ADR. To change a decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change (or in the same pull request as the code change).
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
