# Architecture (arc42)

This folder describes the architecture of the School and College ERP using the
arc42 template (https://arc42.org). It has one file per section.

The repository holds two runtimes built from one specification. The first is a
production ASP.NET MVC 5 application (`src/SchoolErp.Web`) with a SQL Server
schema (`database/schema.sql`). It is meant for an institution to run on its own
host. The second is a static browser demo (`docs/`) that runs entirely in the
browser with no server. Both implement the same rules: grading, student
identifiers, attendance eligibility and fee calculation. The rules in the
production code live in a shared C# library (`src/SchoolErp.Domain`) with unit
tests. The browser demo has its own JavaScript copy of the rules.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Related: [requirements traceability matrix](../requirements/traceability-matrix.md),
[ADR index](../adr/README.md), and the root [ARCHITECTURE.md](../../ARCHITECTURE.md).
