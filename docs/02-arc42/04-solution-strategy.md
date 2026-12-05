# 4. Solution strategy

The strategy has one main idea and several supporting choices. Each choice links to the decision record that explains it.

## Main idea: one specification, two runtimes

The system is specified once, and two runtimes implement it. The production runtime is ASP.NET MVC 5 with SQL Server, which the institution runs. The browser demo runs with no server and shows the whole system with no real login. Both runtimes implement the same rules: grading, the identifier format, attendance eligibility, module switches and the fee ledger. The production rules are in a shared C# library. The demo rules are in JavaScript. See [ADR-0002](../04-adr/0002-two-runtimes-browser-twin-and-mvc-app.md).

## Supporting choices

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Correct rules in one tested place | Rules in a dependency-free library (`src/SchoolErp.Domain`), with xUnit tests | [ADR-0003](../04-adr/0003-domain-rules-in-netstandard-library.md) |
| Fast, role-based access without a query per page | Forms authentication with roles written into the ticket | [ADR-0004](../04-adr/0004-forms-authentication-with-roles-in-ticket.md) |
| Reviewed schema, safe identifiers | Database-first EF 6 with `database/schema.sql`, and two stored procedures | [ADR-0005](../04-adr/0005-database-first-ef6-with-sql-procedures.md) |
| Demo with no server and small downloads | Computed baseline from a seed, and a visitor delta in `localStorage` | [ADR-0006](../04-adr/0006-derived-data-with-write-overlay.md) |
| Nightly backup and queued email | Hangfire recurring jobs on SQL Server | [ADR-0007](../04-adr/0007-hangfire-for-background-jobs.md) |
| Low memory, simple wiring | Services created by hand in a static composition root, no DI container | [ADR-0008](../04-adr/0008-manual-composition-without-di-container.md) |
| Module switches that cannot be bypassed | `RequireModuleAttribute` on each controller | Not recorded as an ADR; the code comments give the reason (inferred) |

## Structure of the production app

- Controllers handle HTTP requests and call services.
- Services hold the workflow: admission, exams, attendance, fees, notifications, backups and audit.
- The domain library holds the rules that services call.
- Entities and the EF context map to the schema.

See [building block view](05-building-block-view.md) for the detail and [C4 Level 3](../03-c4-model/03-component.md) for the diagram.

## How quality goals are met

- Correctness of grades and fees: the rules are in one tested place, and services call them rather than copying them. Results are computed for every candidate in a class when marks change (`src/SchoolErp.Web/Services/ExamService.cs`, methods `SaveMarks` and `RecomputeStoredResult`).
- Small host: lazy loading is off, and a class's marks are loaded in one query (`src/SchoolErp.Web/Data/SchoolErpContext.cs`, `src/SchoolErp.Web/Services/ExamService.cs`, method `Tabulate`).
- Security: a global authorisation filter, a PBKDF2 password hash with a per-user salt, and a sign-in lockout (`src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/Controllers/AccountController.cs`).
- Identifier permanence: the identifier is the primary key of the students table, and admission locks the monthly counter row (`database/schema.sql`).

**Evidence:** `src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/Controllers/AccountController.cs`, `src/SchoolErp.Web/Services/ExamService.cs`, `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `database/schema.sql`
