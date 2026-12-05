# 9. Architecture decisions

Each significant decision is recorded as an ADR in `docs/04-adr/`. The table lists every ADR. The index with the add-a-decision steps is [04-adr/README.md](../04-adr/README.md).

| ADR | Title | Status | Date | Section of this document it shapes |
|-----|-------|--------|------|-------------------------------------|
| [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 | [Section 4](04-solution-strategy.md) |
| [ADR-0002](../04-adr/0002-two-runtimes-browser-twin-and-mvc-app.md) | Two runtimes: browser demo and ASP.NET MVC app | accepted | 2026-08-12 | [Section 4](04-solution-strategy.md), [section 5](05-building-block-view.md) |
| [ADR-0003](../04-adr/0003-domain-rules-in-netstandard-library.md) | Domain rules in a netstandard2.0 library | accepted | 2026-08-12 | [Section 5](05-building-block-view.md) |
| [ADR-0004](../04-adr/0004-forms-authentication-with-roles-in-ticket.md) | Forms authentication with roles in the ticket | accepted | 2026-08-12 | [Section 8](08-crosscutting-concepts.md) |
| [ADR-0005](../04-adr/0005-database-first-ef6-with-sql-procedures.md) | Database-first EF6 with SQL procedures | accepted | 2026-08-12 | [Section 7](07-deployment-view.md), [section 8](08-crosscutting-concepts.md) |
| [ADR-0006](../04-adr/0006-derived-data-with-write-overlay.md) | Derived demo data with a write overlay | accepted | 2026-08-12 | [Section 8](08-crosscutting-concepts.md) |
| [ADR-0007](../04-adr/0007-hangfire-for-background-jobs.md) | Hangfire on SQL Server for background jobs | accepted | 2026-08-12 | [Section 4](04-solution-strategy.md), [section 6](06-runtime-view.md) |
| [ADR-0008](../04-adr/0008-manual-composition-without-di-container.md) | Manual composition without a dependency injection container | accepted | 2026-08-12 | [Section 5](05-building-block-view.md) |

Dates are the first git commit that shows the decision in the code. Records 0002 to 0008 were backfilled from the code, so their original decision dates are not recorded.
