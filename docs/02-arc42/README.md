# Architecture (arc42)

The School and College ERP serves one institution. It has a school section (KG to Class 10) and a college section (Class 11 to 12), and it covers about 3,000 students (`README.md`). The repository has two runtimes built from one specification. The first is a production ASP.NET MVC 5 application (`src/SchoolErp.Web`) with a SQL Server schema (`database/schema.sql`), for the institution to run on its own host. The second is a static browser demo (`docs/`) with no server. Both follow the same rules for grading, student identifiers, attendance eligibility and fees. The production rules live in a shared C# library (`src/SchoolErp.Domain`) with unit tests. The demo has its own JavaScript copy of the rules.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the system does, its modules and the five quality goals in priority order |
| 2 | [Architecture constraints](02-architecture-constraints.md) | .NET Framework 4.8 and SQL Server, the free-host limits, and the rule that the domain library has no web or database code |
| 3 | [Context and scope](03-context-and-scope.md) | Staff, parents, students and visitors; the SMTP relay, planned backup and SMS links; the interfaces |
| 4 | [Solution strategy](04-solution-strategy.md) | One specification and two runtimes; how each quality goal is met |
| 5 | [Building block view](05-building-block-view.md) | The domain library, the web app and the demo, with their source folders |
| 6 | [Runtime view](06-runtime-view.md) | Sign-in with lockout, admitting a student, and saving marks with result recomputation |
| 7 | [Deployment view](07-deployment-view.md) | How it is built and run, the configuration keys, and the demo hosting |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Authentication, passwords, validation, errors, audit, persistence, time and Bangla text |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The ADR list, with links to each record |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios with their verification status |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Ranked list of gaps found in the code, with mitigations |
| 12 | [Glossary](12-glossary.md) | Domain terms and acronyms |

## Quick tour

For a ten-minute overview, read [§1 Introduction and goals](01-introduction-and-goals.md), [§3 Context and scope](03-context-and-scope.md), [§4 Solution strategy](04-solution-strategy.md) and [§5 Building block view](05-building-block-view.md). The diagrams are in the [C4 model](../03-c4-model/README.md). The requirements are in the [traceability matrix](../05-rtm/README.md).

**Evidence:** `README.md`, `school_college_erp_requirements.md`, `src/SchoolErp.Web/`, `src/SchoolErp.Domain/`, `docs/`
