# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date above is the day this record was created. The dates of the other decisions are unknown.

## Context
The repository has a production design and a browser demo. Several choices shape both. The reasons for them sit in code comments, a README and a specification. They are easy to lose when someone new reads the code. The code also has a few places where the stated reasoning and the actual code differ, so the reasons need a home that is checked when code changes.

## Decision
We record architecture decisions as numbered Markdown files in `docs/adr/`, using the Nygard format. An accepted record is never rewritten. A changed decision gets a new record that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep the reasoning in code comments only
- **Pros**: The reasoning sits next to the code it explains. Nothing extra to maintain.
- **Cons**: Comments do not list the options that were rejected. They are hard to find across two runtimes.
- **Why not**: The same decision spans C#, JavaScript and SQL. A single record shows the whole picture (inferred).

### Alternative 2: Keep decisions in the root ARCHITECTURE.md file
- **Pros**: One file already exists at the repository root.
- **Cons**: The file mixes description with decisions. It has no history and no status.
- **Why not**: Decisions need a status and a number so they can be superseded (inferred).

## Consequences
### Positive
- Reviewers can see why a choice was made before they change it.
- Changes to a decision leave a trail.

### Negative
- Each significant change needs one more file and a row in the index.

### Risks
- Records are only useful if they are kept current. The rule is in `docs/README.md`.
