---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the current design are hard to recover. The repository holds three small projects, and the root notes (`ARCHITECTURE.md`, `CLAUDE.md`) describe what exists but not why. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

The owner commits straight to `main`. The same commit (or pull request) as the code change includes a new ADR when the architecture changes, and the [ADR index](README.md) lists every record. Reviewers check this when they read the change.

## More Information

Decisions made before this ADR were backfilled from the code on 2026-12-06 and are listed in the [ADR index](README.md). This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. Its date is 2026-12-05 because the first git evidence of this decision is commit `df7f473`, which added the record. Evidence: `ARCHITECTURE.md`, `CLAUDE.md`, `docs/04-adr/README.md`. MADR: https://adr.github.io/madr/
