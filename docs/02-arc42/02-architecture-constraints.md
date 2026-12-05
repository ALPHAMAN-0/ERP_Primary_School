# 2. Architecture constraints

Constraints limit the design. They come from the specification, the hosting plan and the conventions in the repository.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| .NET Framework 4.8 and ASP.NET MVC 5 with Razor views | `src/SchoolErp.Web/SchoolErp.Web.csproj` and `src/SchoolErp.Web/Web.config` (`targetFramework="4.8"`); specification section 2 |
| SQL Server is the only production database, with Unicode columns | `database/schema.sql` (header: "SQL Server 2019+"); specification section 2 |
| Entity Framework 6, database-first, lazy loading off | `src/SchoolErp.Web/Data/SchoolErpContext.cs` (`LazyLoadingEnabled = false`). See [ADR-0005](../04-adr/0005-database-first-ef6-with-sql-procedures.md) |
| Hangfire 1.8 with SQL Server job storage | `src/SchoolErp.Web/packages.config`, `src/SchoolErp.Web/App_Start/AppConfig.cs`. See [ADR-0007](../04-adr/0007-hangfire-for-background-jobs.md) |
| Domain library targets netstandard2.0 and has no dependencies | `src/SchoolErp.Domain/SchoolErp.Domain.csproj` (no package or assembly references); `CLAUDE.md`. See [ADR-0003](../04-adr/0003-domain-rules-in-netstandard-library.md) |
| Browser demo has no build step | Plain ES modules served over HTTP. `README.md` (running it locally), `docs/index.html`, `CLAUDE.md` |
| The web app builds on Windows only | System.Web cannot be restored on macOS (`README.md`, "Known limits"). Build uses MSBuild |
| Tests use xUnit on net9.0 | `src/SchoolErp.Domain.Tests/SchoolErp.Domain.Tests.csproj`. Domain rules only |

## Hosting constraints

These come from the specification, section 3. The target is a free shared ASP.NET host.

- 5 GB of website storage, 256 MB of RAM and one database of at most 1 GB.
- A subdomain only, with no custom domain.
- No uptime guarantee and no automatic backups from the host.
- No email accounts from the host.

The design follows from these limits. The app creates its services by hand and does not use a DI container ([ADR-0008](../04-adr/0008-manual-composition-without-di-container.md)). Hangfire polls once a minute. The nightly backup goes off-site, though that upload is not yet wired (see [deployment view](07-deployment-view.md)).

## Data constraints

- Student identifiers have the form `YYMMSSSS`. They are permanent and never reused. The serial is capped at 9,999 per month (`src/SchoolErp.Domain/Identity/StudentIdentifier.cs`).
- Money is `DECIMAL(12,2)`. Floating point is not used for money (`src/SchoolErp.Web/Data/SchoolErpContext.cs`, `database/schema.sql`).
- No binary files in the database. Uploads belong on the filesystem (specification section 14, `database/schema.sql` header).

## Organisational and convention constraints

- The rules are written once in the domain library and once in the browser demo. The repository has no test that checks the two copies agree (see [risks](11-risks-and-technical-debt.md), R-05).
- Module switches are enforced at the controller boundary (`src/SchoolErp.Web/Filters/RequireModuleAttribute.cs`), not only in the navigation.
- Migrations are not enabled. The schema changes by a reviewed script (`src/SchoolErp.Web/Data/SchoolErpContext.cs` header comment).
- The `docs/` folder is also the GitHub Pages site for the demo. Documentation added there must not break the site build, and the project's own files in `docs/` are not changed by documentation work.
- The owner commits straight to `main`. Documentation changes go in the same commit as the code change they describe.
- Code comments are the main place where reasons are written. Some are out of date, as recorded in [risks](11-risks-and-technical-debt.md), R-13.

**Evidence:** `src/SchoolErp.Web/SchoolErp.Web.csproj`, `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/packages.config`, `src/SchoolErp.Domain/SchoolErp.Domain.csproj`, `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `database/schema.sql`, `README.md`, `CLAUDE.md`
