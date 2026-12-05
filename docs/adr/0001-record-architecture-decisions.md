# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was created.

## Context
The repository holds three small projects and an older set of architecture notes at the root (`ARCHITECTURE.md`, `CLAUDE.md`). Those notes describe what exists but do not say why choices were made. Later changes need a place to explain the reasons.

## Decision
We record architecture decisions as ADRs in `docs/adr`, one Markdown file per decision, using the format in [template.md](template.md). Each accepted ADR is kept as written. A later decision supersedes it with a new ADR.

## Alternatives Considered
### Alternative 1: Keep decisions only in the root notes
- **Pros**: Nothing new to maintain. The notes already exist.
- **Cons**: The notes describe what exists, not why. They are already partly out of date (see [section 11](../architecture/11-risks-and-technical-debt.md), R10).
- **Why not**: Reasons would be lost when the notes change. (inferred)

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit outside a pull request.
- **Cons**: Docs drift away from the code. They are not reviewed with code changes.
- **Why not**: The repository rules require docs to change in the same pull request as the code. (inferred)

## Consequences
### Positive
- Decisions have a reason and a date (or "unknown").
- Reviewers see decision changes in pull requests.

### Negative
- Each significant change needs a new file.

### Risks
- ADRs may be skipped for small changes that later prove important. Review the list in [ADR index](README.md) when the architecture changes.
