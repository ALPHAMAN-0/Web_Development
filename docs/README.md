# Web_Development documentation

This folder documents the repository as a collection of three small, independent web projects:

| Project | Folder | What it is |
|---------|--------|------------|
| LogIn Page | `LogIn Page` | Static login form with a small Express server |
| Foodio | `Restaurant Website/foodio` | Restaurant site built with Next.js (App Router), TypeScript and Tailwind CSS |
| VPS Production Server | `VPS Production/Server` | Small Express server for a VPS deployment exercise |

The repository is a learning collection. Each project has its own `package.json`. Read the [top-level README](../README.md) for the learning plan and run commands.

## What each folder holds

| Folder | Contents |
|--------|----------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture Decision Records, with an index and a blank template |
| [requirements/](requirements/traceability-matrix.md) | Requirements traceability matrix (requirements to design, code and tests) |

## Existing notes outside this folder

The repository root already has notes from an earlier pass. They are left unchanged here:

- [../README.md](../README.md) - project overview and run commands
- [../ARCHITECTURE.md](../ARCHITECTURE.md) - short architecture note with a directory map
- [../CLAUDE.md](../CLAUDE.md) - build and run commands and rules for tools
- [../Restaurant Website/CLAUDE.md](../Restaurant Website/CLAUDE.md) - Foodio project notes (some parts are out of date, see [risks](architecture/11-risks-and-technical-debt.md))

Where the arc42 files and these notes disagree, the code is the source of truth.

## Docs as code

These rules apply to this repository:

1. Docs live in the repository next to the code, as Markdown files with Mermaid diagrams.
2. Change the docs in the same pull request as the code they describe.
3. A new architectural decision gets a new ADR in [adr/](adr/README.md). Never rewrite an accepted ADR. Supersede it with a new one and mark the old one as superseded.
4. Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
5. Do not put secrets, real credentials or personal data in the docs. Name environment variables, but never their values.
