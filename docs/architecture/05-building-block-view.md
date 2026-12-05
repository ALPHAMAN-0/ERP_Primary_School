# 5. Building block view

## Level 1: the main blocks

```mermaid
flowchart TD
    Spec["Specification file"] --> Domain["Domain library"]
    Spec --> Schema["Database schema script"]
    Spec --> Demo["Browser demo"]
    Domain --> DomainTests["Domain unit tests"]
    Domain --> Web["Web app"]
    Schema --> Web
    Web --> Db[("SQL Server")]
    Demo --> Browser["Visitor browser storage"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Specification | The requirements that both runtimes implement | `school_college_erp_requirements.md` |
| Domain library | Pure rules: grading, identifiers, attendance, fees, calendar, Bangla digits | `src/SchoolErp.Domain` |
| Domain unit tests | Checks the rules in the domain library | `src/SchoolErp.Domain.Tests` |
| Web app | Controllers, views, services and data access for the production system | `src/SchoolErp.Web` |
| Database schema | Tables, views and stored procedures for SQL Server | `database/schema.sql` |
| Browser demo | Static single-page app with its own copy of the rules and a write overlay | `docs/` |

Note: the browser demo, the web app and the schema all implement the rules from
the specification. The domain library is the only place the C# rules are
written. The browser demo has its own JavaScript copy.

## Level 2: the domain library

```mermaid
flowchart LR
    Grading["Grading"] --> GradeScale["GradeScale and bands"]
    Grading --> ResultCalc["ResultCalculator and ResultRanker"]
    Attendance["Attendance"] --> AttCalc["AttendanceCalculator"]
    Fees["Fees"] --> FeeCalc["FeeCalculator and waivers"]
    Identity["Identity"] --> StudentId["StudentIdentifier"]
    Common["Common"] --> Calendar["AcademicCalendar"]
    Common --> Bangla["BanglaFormatter"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Grading | Grade bands, GPA per subject and per term, class ranking | `src/SchoolErp.Domain/Grading/` |
| Attendance | Status codes, summary, 70 percent eligibility threshold | `src/SchoolErp.Domain/Attendance/AttendanceCalculator.cs` |
| Fees | Waivers, invoice totals, late fine cap, invoice status | `src/SchoolErp.Domain/Fees/FeeCalculator.cs` |
| Identity | Format and parse of `YYMMSSSS` identifiers, monthly capacity | `src/SchoolErp.Domain/Identity/StudentIdentifier.cs` |
| Common | Working-week calendar and Bangla numerals and dates | `src/SchoolErp.Domain/Common/` |

## Level 2: the web app

```mermaid
flowchart TD
    Filters["Filters: RequireModule"] --> Controllers["Controllers"]
    Controllers --> Services["Services"]
    Controllers --> Views["Razor views"]
    Services --> Data["Data context and entities"]
    Services --> Domain["Domain library"]
    AppStart["App_Start: routes, filters, Hangfire, service locator"] --> Controllers
    AppStart --> Services
    Data --> Db[("SQL Server")]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| App start | Routes, global authorisation filter, Hangfire jobs, composition root | `src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/Global.asax.cs` |
| Filters | Module switch gate: `RequireModuleAttribute` | `src/SchoolErp.Web/Filters/RequireModuleAttribute.cs` |
| Controllers | Account, students, exams, admissions, attendance, fees, notices, portal, settings, home | `src/SchoolErp.Web/Controllers/` |
| Services | Admission, exams, attendance, fees, notifications, module switches, audit, backup | `src/SchoolErp.Web/Services/` |
| Data | EF6 context and entity classes | `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `src/SchoolErp.Web/Data/Entities/Entities.cs` |
| View models | Data shapes used by views | `src/SchoolErp.Web/ViewModels/ViewModels.cs` |
| Views | Razor pages for each area, and a shared layout | `src/SchoolErp.Web/Views/` |
| Client script | Script bundle named bundles/app in the bundle configuration | `src/SchoolErp.Web/Scripts/app.js` |

All controllers derive from `BaseController`, an abstract base class in
`src/SchoolErp.Web/Controllers/BaseController.cs`. It provides one database
context per request, the current user, and flash messages. The
`AccountController` handles sign-in, sign-out and password change. It is marked
`AllowAnonymous` for the whole class. A global authorisation filter requires sign-in for every other action, unless the action opts out with `AllowAnonymous`.

The services include these notable types:

- `AdmissionService` in `src/SchoolErp.Web/Services/AdmissionService.cs`
  admits a student inside a serializable transaction.
- `ExamService` in `src/SchoolErp.Web/Services/ExamService.cs` fetches marks
  and hands them to the domain library. It holds no grading code.
- `BackupService` in `src/SchoolErp.Web/Services/BackupService.cs` exports a
  database backup and compresses it. The off-site upload is not wired.
- `NotificationService` in `src/SchoolErp.Web/Services/SupportServices.cs`
  queues email and SMS and sends email through `SmtpClient`.

## Level 2: the browser demo

```mermaid
flowchart TD
    App["app.js entry"] --> Router["router.js"]
    App --> Store["store.js overlay"]
    App --> Auth["auth.js roles and switches"]
    App --> Modules["Screen modules"]
    Modules --> Core["Core: domain, data, facilities, analytics, ui"]
    Core --> Spec["spec.js"]
    Core --> Store
    Core --> Clock["clock.js"]
    Store --> Storage["localStorage"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Boots the app, wires routes, renders the shell | `docs/assets/js/app.js` |
| Specification | Constants and the domain specification | `docs/assets/js/core/spec.js` |
| Domain rules | GPA, identifiers, fees, dates | `docs/assets/js/core/domain.js` |
| Data | Deterministic roster, attendance and marks | `docs/assets/js/core/data.js` |
| Facilities | Library, transport and hostel rules | `docs/assets/js/core/facilities.js` |
| Analytics | Cached institution-wide figures | `docs/assets/js/core/analytics.js` |
| Overlay | Visitor edits stored as a delta | `docs/assets/js/core/store.js` |
| Auth | Role switcher and module switches | `docs/assets/js/core/auth.js` |
| Clock | Single source of "now" (the Time Machine) | `docs/assets/js/core/clock.js` |
| Router | Hash routing | `docs/assets/js/core/router.js` |
| UI | Escaped templates and components | `docs/assets/js/core/ui.js` |
| Screen modules | One file for each screen, for example attendance and fees | `docs/assets/js/modules/` |

The browser demo also has `docs/sw.js`, a service worker that caches the app
shell for offline use.

## Level 2: the domain library, what each type does

Only the public types are listed. The full list is in the source.

- `GradeScale` and `GradeBand` define the bands from the specification section 7.
- The Compute method of ResultCalculator returns a `TermResult` with GPA, letter and failed subjects.
- The Rank method of ResultRanker ranks a class by GPA, then total marks.
- `AttendanceCalculator` returns an `AttendanceSummary` with an eligibility flag.
- `FeeCalculator` and `Waivers` compute invoice amounts and waiver applications.
- `StudentIdentifier` formats and parses identifiers and holds the monthly capacity.
