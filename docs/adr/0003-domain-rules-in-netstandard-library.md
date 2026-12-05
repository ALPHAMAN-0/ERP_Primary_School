# ADR-0003: Domain rules in a netstandard2.0 library

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The web project targets .NET Framework 4.8 and cannot be restored on macOS (`README.md`, "Known limits"). The grading, identifier, attendance and fee rules are the parts most likely to be wrong, and a wrong grade is costly. The rules need unit tests that run where the developer works.

## Decision
We put the pure rules in `src/SchoolErp.Domain`, a library that targets netstandard2.0. It has no references to System.Web, Entity Framework or storage. We test it with xUnit in `src/SchoolErp.Domain.Tests`, which targets net9.0. The web project references the library.

## Alternatives Considered
### Alternative 1: Rules inside the web project
- **Pros**: One project, no extra library.
- **Cons**: Tests would need the web project, which needs Windows and .NET Framework.
- **Why not**: The rules could not be tested on macOS (inferred from `README.md`).

### Alternative 2: Library targeting net48 only
- **Pros**: Matches the web project exactly.
- **Cons**: The tests would need Windows and the .NET Framework toolchain.
- **Why not**: The repository chose netstandard2.0 so the tests run on any platform (`src/SchoolErp.Domain/SchoolErp.Domain.csproj`, `CLAUDE.md`).

## Consequences
### Positive
- The grading and fee rules are tested on any machine with the .NET SDK.
- The rules do not depend on the web or the database, so they can be reused.

### Negative
- The services in the web project must map database rows to plain types before they call the rules.

### Risks
- The services can grow their own copy of a rule. The comment in `src/SchoolErp.Web/Services/ExamService.cs` says they must not. Nothing enforces it.
