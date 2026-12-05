# 9. Architecture decisions

Each decision is recorded as an ADR in `docs/adr/`. The table lists every ADR.
The ADR index is [adr/README.md](../adr/README.md).

| ADR | Title | Status | Section of this document it shapes |
|-----|-------|--------|-------------------------------------|
| [ADR-0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | Documentation process, [section 4](04-solution-strategy.md) |
| [ADR-0002](../adr/0002-two-runtimes-browser-twin-and-mvc-app.md) | Two runtimes: browser demo and ASP.NET MVC app | accepted | [Section 4](04-solution-strategy.md), [section 5](05-building-block-view.md) |
| [ADR-0003](../adr/0003-domain-rules-in-netstandard-library.md) | Domain rules in a netstandard2.0 library | accepted | [Section 5](05-building-block-view.md) |
| [ADR-0004](../adr/0004-forms-authentication-with-roles-in-ticket.md) | Forms authentication with roles in the ticket | accepted | [Section 8](08-crosscutting-concepts.md) |
| [ADR-0005](../adr/0005-database-first-ef6-with-sql-procedures.md) | Database-first EF6 with SQL procedures | accepted | [Section 7](07-deployment-view.md), [section 8](08-crosscutting-concepts.md) |
| [ADR-0006](../adr/0006-derived-data-with-write-overlay.md) | Derived demo data with a write overlay | accepted | [Section 8](08-crosscutting-concepts.md) |

Decisions that have no ADR yet are listed here so that a reviewer can decide
whether they need one:

- Manual composition with no DI container (`src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/Controllers/BaseController.cs`).
- Hangfire for the nightly backup and the notification queue (`src/SchoolErp.Web/App_Start/AppConfig.cs`).
- Module switches enforced on the controller, not only in the navigation (`src/SchoolErp.Web/Filters/RequireModuleAttribute.cs`).
- Serializable transactions for admission (`src/SchoolErp.Web/Services/AdmissionService.cs`).
