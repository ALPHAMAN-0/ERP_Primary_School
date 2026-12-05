# 4. Solution strategy

The strategy has one main idea and several supporting choices. Each choice
links to the decision record that explains it.

## Main idea: one specification, two runtimes

The system is specified once. Two runtimes then implement it.

- The production runtime is ASP.NET MVC 5 with SQL Server. It is what the
  institution runs.
- The browser demo runs with no server. It shows the whole system and lets a
  visitor try it. It has no real login.

Both runtimes implement the same rules. The rules are grading, the identifier
format, attendance modes, module switches and the fee ledger. The production
rules are in a shared C# library. The demo rules are in JavaScript. See
[ADR-0002](../adr/0002-two-runtimes-browser-twin-and-mvc-app.md).

## Supporting choices

| Choice | What it means | Decision record |
|--------|---------------|-----------------|
| Rules in a dependency-free library | `src/SchoolErp.Domain` targets netstandard2.0 and has no web or database code. It is unit tested. | [ADR-0003](../adr/0003-domain-rules-in-netstandard-library.md) |
| Forms authentication with roles in the ticket | Roles are written into the sign-in cookie. The app does not query roles on each request. | [ADR-0004](../adr/0004-forms-authentication-with-roles-in-ticket.md) |
| Database-first EF6 with SQL procedures | `database/schema.sql` is the authority. EF6 maps to it. Identifier allocation and term results use stored procedures. | [ADR-0005](../adr/0005-database-first-ef6-with-sql-procedures.md) |
| Derived data with a write overlay (demo) | The demo computes its baseline data from a seed. Visitor edits are stored as a delta in `localStorage`. | [ADR-0006](../adr/0006-derived-data-with-write-overlay.md) |
| Manual composition, no DI container | `ServiceLocator` in `src/SchoolErp.Web/App_Start/AppConfig.cs` creates services by hand. | Not recorded as an ADR (the code comments give the reason) |
| Hangfire for background work | Nightly backup at 02:00 Bangladesh time, and a notification drain every 15 minutes | `src/SchoolErp.Web/App_Start/AppConfig.cs` |
| Module switches enforced at the controller | `[RequireModule]` attributes on controllers | `src/SchoolErp.Web/Filters/RequireModuleAttribute.cs` |

## Structure of the production app

The web app is split by responsibility:

- Controllers handle HTTP requests and call services.
- Services hold the workflow: admission, exams, attendance, fees,
  notifications, backups and audit.
- The shared domain library holds the rules that services call.
- Entities and the EF context map to the schema.

See [building block view](05-building-block-view.md) for the detail.

## How quality goals are met

- Correctness of grades and fees: rules are in one tested place, and services
  do not duplicate them. See [quality requirements](10-quality-requirements.md).
- Small host: the app avoids lazy loading, avoids multiple active result sets,
  and loads a whole class's marks in one query (`src/SchoolErp.Web/Data/SchoolErpContext.cs`,
  `src/SchoolErp.Web/Services/ExamService.cs`, method `Tabulate`).
- Security: a global authorisation filter, a password hash with a per-user salt,
  and a login lockout (`src/SchoolErp.Web/App_Start/AppConfig.cs`,
  `src/SchoolErp.Web/Controllers/AccountController.cs`).
