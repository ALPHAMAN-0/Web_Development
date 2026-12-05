# Web_Development: documentation

Web_Development is a learning repository with four small web projects: a login page with a small Express server, the Foodio restaurant site built with Next.js (App Router), TypeScript and Tailwind CSS, and a small Express server for a VPS deployment exercise. It is not a product, and it holds sample data only.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code, deployment | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the repository | [arc42 section 1](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running a project | [arc42 section 7, Deployment view](02-arc42/07-deployment-view.md) |

## Notes outside this folder

The repository root already has notes from an earlier pass. They are not in `docs/` and are left unchanged here:

- [../README.md](../README.md): project overview and run commands
- [../ARCHITECTURE.md](../ARCHITECTURE.md): short architecture note with a directory map
- [../CLAUDE.md](../CLAUDE.md): build and run commands and rules for tools
- [../Restaurant Website/CLAUDE.md](../Restaurant Website/CLAUDE.md): Foodio project notes (some parts are out of date, see [arc42 section 11](02-arc42/11-risks-and-technical-debt.md), R10)

Where the arc42 files and these notes disagree, the code is the source of truth.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `df7f473` | Whole repository. Migrated from the 2026-12-05 layout (architecture, adr and requirements folders) to the five pillars. Facts re-checked against the code at this commit |
