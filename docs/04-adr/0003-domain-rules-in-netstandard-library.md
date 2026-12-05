---
status: accepted
date: 2026-08-12
decision-makers: project maintainers
---

# Domain rules in a netstandard2.0 library

## Context and Problem Statement

The web project targets .NET Framework 4.8 and cannot be restored on macOS (`README.md`, "Known limits"). The grading, identifier, attendance and fee rules are the parts most likely to be wrong, and a wrong grade is costly. How can those rules be unit tested where the developer works?

## Decision Drivers

* Grading and fee rules need automated tests
* The web project needs Windows and .NET Framework to build
* The web project must still use the rules

## Considered Options

* Rules inside the web project
* A library that targets net48 only
* A library that targets netstandard2.0, with tests on net9.0

## Decision Outcome

Chosen option: "A library that targets netstandard2.0, with tests on net9.0", because the library is referenced by the .NET Framework web project and its tests run on any platform with the .NET SDK.

### Consequences

* Good, because the grading and fee rules are tested on any machine with the .NET SDK.
* Good, because the rules do not depend on the web or the database, so they can be reused.
* Bad, because the services in the web project must map database rows to plain types before they call the rules.

### Confirmation

`src/SchoolErp.Domain/SchoolErp.Domain.csproj` targets netstandard2.0 and has no package or assembly references. `src/SchoolErp.Domain.Tests/SchoolErp.Domain.Tests.csproj` targets net9.0 and references the library. `CLAUDE.md` says the library must stay free of `System.Web`, EF and storage code.

## Pros and Cons of the Options

### Rules inside the web project

* Good, because there is one project and no extra library.
* Bad, because the tests would need the web project, which needs Windows and .NET Framework (inferred from `README.md`).

### Library targeting net48 only

* Good, because it matches the web project exactly.
* Bad, because the tests would need Windows and the .NET Framework toolchain.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/SchoolErp.Domain/SchoolErp.Domain.csproj`, `src/SchoolErp.Domain.Tests/SchoolErp.Domain.Tests.csproj`, `README.md`, `CLAUDE.md`, `src/SchoolErp.Web/Services/ExamService.cs`. The original decision date is the first commit that added the library (2026-08-12). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Known drift risk: the code comment in `src/SchoolErp.Web/Services/ExamService.cs` says services must not copy a rule. Nothing enforces it.
