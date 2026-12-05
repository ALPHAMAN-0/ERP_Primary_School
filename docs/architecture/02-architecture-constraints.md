# 2. Architecture constraints

Constraints limit the design. They come from the specification, the hosting
plan and the way the team works.

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| .NET Framework 4.8 and ASP.NET MVC 5 | The production web app targets `net48` and uses Razor views | `src/SchoolErp.Web/SchoolErp.Web.csproj`, specification section 2 |
| SQL Server | The only production database. Unicode columns are required. | `database/schema.sql`, specification section 2 |
| Entity Framework 6 | Used as the data access layer. Lazy loading is off. | `src/SchoolErp.Web/Data/SchoolErpContext.cs` |
| Hangfire on SQL Server | Background jobs (nightly backup, notification queue) | `src/SchoolErp.Web/App_Start/AppConfig.cs` |
| Shared rules library targets netstandard2.0 | So that .NET Framework 4.8 can reference it, and the tests can run on other platforms | `src/SchoolErp.Domain/SchoolErp.Domain.csproj` |
| Domain library has no dependencies | No System.Web, no EF, no storage in `src/SchoolErp.Domain` | `src/SchoolErp.Domain/SchoolErp.Domain.csproj` (no package or assembly references), `CLAUDE.md` |
| Browser demo has no build step | Plain ES modules served over HTTP. No dependencies. | `README.md` (running it locally), `docs/index.html` |
| Web app builds on Windows only | System.Web cannot be restored on macOS. Build uses MSBuild. | `README.md` (building it), `src/SchoolErp.Web/SchoolErp.Web.csproj` |
| Tests use xUnit on net9.0 | Domain tests only | `src/SchoolErp.Domain.Tests/SchoolErp.Domain.Tests.csproj` |

## Hosting constraints

These come from the specification, section 3. The target is the MonsterASP
free tier.

- 5 GB website storage, 256 MB RAM, one database of at most 1 GB.
- A subdomain only, with no custom domain.
- No uptime guarantee and no automatic backups from the host.
- No email accounts from the host.

The design follows from these limits. Examples: the app avoids a DI container,
Hangfire polls once a minute, queries load everything they need in one pass,
and nightly backups go off-site (see [deployment view](07-deployment-view.md)).

## Data constraints

- Student identifiers have the form `YYMMSSSS`. They are permanent and never
  reused. The serial is capped at 9,999 per month (`src/SchoolErp.Domain/Identity/StudentIdentifier.cs`).
- Money is `DECIMAL(12,2)`. Floating point is not used for money
  (`src/SchoolErp.Web/Data/SchoolErpContext.cs`).
- No binary files in the database. Uploads belong on the filesystem
  (specification section 14).

## Organisational and convention constraints

- The rules are written once in the domain library and once in the browser demo.
  Both copies follow the same specification. The repository does not contain a
  test that checks the two copies agree (inferred, see
  [risks](11-risks-and-technical-debt.md)).
- Module switches are enforced at the controller boundary
  (`src/SchoolErp.Web/Filters/RequireModuleAttribute.cs`), not only in the navigation.
- Migrations are not enabled. The schema is changed by a reviewed script
  (`src/SchoolErp.Web/Data/SchoolErpContext.cs` header comment).
- The `docs/` folder is the GitHub Pages site for the demo. Documentation pages
  added there must not break the Jekyll build. See `docs/README.md`.
- Documentation follows the docs-as-code rules in `docs/README.md`.
