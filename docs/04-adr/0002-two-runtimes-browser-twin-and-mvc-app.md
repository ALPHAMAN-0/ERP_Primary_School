---
status: accepted
date: 2026-08-12
decision-makers: project maintainers
---

# Two runtimes: browser demo and ASP.NET MVC app

## Context and Problem Statement

The specification sets the production stack as ASP.NET MVC 5 on .NET Framework 4.8 with SQL Server, hosted on a free shared host (`school_college_erp_requirements.md`, sections 2 and 3). The project also has to show the system to people who cannot run that stack. GitHub Pages serves static files only (`README.md`, "The problem this repo solves twice"). Both places must follow the same rules. How should the repository provide a runnable view and the production system?

## Decision Drivers

* The production stack cannot run on GitHub Pages
* Visitors need a live, runnable view with no install
* The same rules must hold in both runtimes

## Considered Options

* Production app with screenshots for the demo
* Production app and a static browser demo in one repository
* A demo that calls a server with seeded data

## Decision Outcome

Chosen option: "Production app and a static browser demo in one repository", because it gives a live view that needs no server and keeps the production code in its own folder. Both implement the rules from one specification.

### Consequences

* Good, because the demo runs with no install and no server.
* Good, because the production rules are tested in a library that runs on any platform.
* Bad, because each rule exists twice, once in C# and once in JavaScript. The repository has no automated check that the two copies agree.
* Bad, because every change to a rule has to be made in both places.

### Confirmation

Compare the rules in `src/SchoolErp.Domain` with `docs/assets/js/core/domain.js` when either changes. No test does this today (see arc42 section 11, R-05).

## Pros and Cons of the Options

### Production app only, with screenshots for the demo

* Good, because there is one runtime to maintain.
* Bad, because there is no live, runnable view of the system. The rules cannot be tried without Windows and SQL Server.
* Neutral, because the README says a live demo was the aim (`README.md`). The reason this option was not chosen is not recorded (inferred).

### Demo that calls a server with seeded data

* Good, because the demo would share code with the production app.
* Bad, because GitHub Pages cannot run a server, and a hosted server would be a second system to run (inferred from `README.md`).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `school_college_erp_requirements.md`, `README.md`, `docs/index.html`, `src/SchoolErp.Web/SchoolErp.Web.csproj`. The original decision date is the first commit that added both runtimes (2026-08-12). The original reasoning was not recorded; points marked (inferred) are reconstructed.
