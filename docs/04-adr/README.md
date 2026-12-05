# Architecture Decision Records

This folder records the significant technical decisions of the School and College ERP in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-two-runtimes-browser-twin-and-mvc-app.md) | Two runtimes: browser demo and ASP.NET MVC app | accepted | 2026-08-12 |
| [0003](0003-domain-rules-in-netstandard-library.md) | Domain rules in a netstandard2.0 library | accepted | 2026-08-12 |
| [0004](0004-forms-authentication-with-roles-in-ticket.md) | Forms authentication with roles in the ticket | accepted | 2026-08-12 |
| [0005](0005-database-first-ef6-with-sql-procedures.md) | Database-first EF6 with SQL procedures | accepted | 2026-08-12 |
| [0006](0006-derived-data-with-write-overlay.md) | Derived demo data with a write overlay | accepted | 2026-08-12 |
| [0007](0007-hangfire-for-background-jobs.md) | Hangfire on SQL Server for background jobs | accepted | 2026-08-12 |
| [0008](0008-manual-composition-without-di-container.md) | Manual composition without a dependency injection container | accepted | 2026-08-12 |

Dates are the first git commit that shows the decision in the code. ADRs 0002 to 0008 were backfilled from the code, so their original decision dates are not recorded.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is on `main`, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
