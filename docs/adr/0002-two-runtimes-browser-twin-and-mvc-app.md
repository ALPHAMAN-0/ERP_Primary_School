# ADR-0002: Two runtimes: browser demo and ASP.NET MVC app

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The specification sets the production stack as ASP.NET MVC 5 on .NET Framework 4.8 with SQL Server, hosted on a free shared host (`school_college_erp_requirements.md`, sections 2 and 3). The repository also has to show the system to people who cannot run that stack. GitHub Pages serves static files only (`README.md`, "The problem this repo solves twice"). The same rules must hold in both places.

## Decision
We keep a production ASP.NET MVC application and a static browser demo in the same repository. Both implement the rules from one specification. The demo lives in `docs/`, and the production code lives in `src/`.

## Alternatives Considered
### Alternative 1: Production app only, with screenshots for the demo
- **Pros**: One runtime to maintain.
- **Cons**: No live, runnable view of the system. The rules cannot be tried without Windows and SQL Server.
- **Why not**: The README says a live demo was the aim (`README.md`). The reason it was not chosen is inferred.

### Alternative 2: Demo that calls a server with seeded data
- **Pros**: The demo would share code with the production app.
- **Cons**: GitHub Pages cannot run a server. A hosted server would be a second system to run.
- **Why not**: Static hosting is the stated constraint for the demo (inferred from `README.md`).

## Consequences
### Positive
- The demo runs with no install and no server.
- The production rules are tested in a library that runs on any platform.

### Negative
- Each rule exists twice, once in C# and once in JavaScript. The repository has no automated check that the two copies agree.
- Every change to a rule has to be made in both places.

### Risks
- The copies can drift. The browser-side test files named in `README.md` are not in the repository. See [risks](../architecture/11-risks-and-technical-debt.md).
