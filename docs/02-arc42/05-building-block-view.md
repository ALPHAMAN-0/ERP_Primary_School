# 5. Building block view

This section describes the main building blocks of the system and what each one is responsible for. The diagrams are in the C4 model: [Level 2 containers](../03-c4-model/02-container.md) and [Level 3 components](../03-c4-model/03-component.md).

## Level 1: the main blocks

The specification feeds the domain library, the schema and the browser demo. The web app uses the domain library and the schema.

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Specification | The requirements that both runtimes implement | `school_college_erp_requirements.md` |
| Domain library | Pure rules: grading, identifiers, attendance, fees, calendar, Bangla numerals and dates | `src/SchoolErp.Domain/` |
| Domain unit tests | Checks the rules in the domain library | `src/SchoolErp.Domain.Tests/` |
| Web app | Controllers, views, services and data access for the production system | `src/SchoolErp.Web/` |
| Database schema | Tables, views and stored procedures for SQL Server | `database/schema.sql` |
| Browser demo | Static single-page app with its own JavaScript copy of the rules and a write overlay | `docs/` |

The domain library is the only place the C# rules are written. The browser demo has its own JavaScript copy, and no test compares the two.

## Level 2: the domain library

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Grading | Grade bands, GPA per subject and per term, class ranking | `src/SchoolErp.Domain/Grading/` |
| Attendance | Status codes, summary, 70 percent eligibility threshold | `src/SchoolErp.Domain/Attendance/AttendanceCalculator.cs` |
| Fees | Waivers, invoice amounts, late fine cap, invoice status | `src/SchoolErp.Domain/Fees/FeeCalculator.cs` |
| Identity | Format and parse of `YYMMSSSS` identifiers, monthly capacity | `src/SchoolErp.Domain/Identity/StudentIdentifier.cs` |
| Common | Working-week calendar, Bangla numerals and dates | `src/SchoolErp.Domain/Common/` |

The grading types are described in [C4 Level 4](../03-c4-model/04-code.md).

## Level 2: the web app

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| App start | Routes, global authorisation filter, Hangfire jobs, composition root | `src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/Global.asax.cs` |
| Filters | Module switch gate: `RequireModuleAttribute` | `src/SchoolErp.Web/Filters/RequireModuleAttribute.cs` |
| Controllers | Account, Students, Admissions, Attendance, Exams, Fees, Notices, Portal, Settings and Home (ten controllers) | `src/SchoolErp.Web/Controllers/` |
| Services | Admission, exams, attendance, fees, notifications, module switches, audit, backup | `src/SchoolErp.Web/Services/` |
| Data | EF 6 context and entity classes | `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `src/SchoolErp.Web/Data/Entities/Entities.cs` |
| View models | Data shapes used by views | `src/SchoolErp.Web/ViewModels/ViewModels.cs` |
| Views | Razor pages for each area and a shared layout | `src/SchoolErp.Web/Views/` |
| Client script | The script bundle named `bundles/app` | `src/SchoolErp.Web/Scripts/app.js` |

All controllers derive from `BaseController` (`src/SchoolErp.Web/Controllers/BaseController.cs`). It creates the database context on first use, and it provides the current user, the signed-in employee, the module service and flash messages (method `Notify`). The `AccountController` is marked `AllowAnonymous` for the whole class, and each of its sensitive actions adds `Authorize` again. A global authorisation filter requires sign-in for every other action.

The services that matter most:

- `AdmissionService` (`src/SchoolErp.Web/Services/AdmissionService.cs`) admits a student inside a serializable transaction.
- `ExamService` (`src/SchoolErp.Web/Services/ExamService.cs`) fetches marks and hands them to the domain library. It holds no grading code of its own. It reads the band table from the `GradeScale` table, and falls back to the default bands in the domain library when that table is empty.
- `BackupService` (`src/SchoolErp.Web/Services/BackupService.cs`) runs a native database backup and compresses it. The off-site upload is not wired.
- `NotificationService` in `src/SchoolErp.Web/Services/SupportServices.cs` queues email and SMS. It sends email through `SmtpClient` and holds SMS rows when no gateway is configured.

## Level 2: the browser demo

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
| Clock | Single source of "now", with a date simulation option | `docs/assets/js/core/clock.js` |
| Router | Hash routing | `docs/assets/js/core/router.js` |
| UI | Escaped templates and components | `docs/assets/js/core/ui.js` |
| Screen modules | One file for each screen, for example attendance and fees | `docs/assets/js/modules/` |

The browser demo also has `docs/sw.js`, a service worker that caches the app shell for offline use.

**Evidence:** `src/SchoolErp.Web/Controllers/BaseController.cs`, `src/SchoolErp.Web/Services/ExamService.cs`, `src/SchoolErp.Web/Services/AdmissionService.cs`, `src/SchoolErp.Web/Services/BackupService.cs`, `src/SchoolErp.Web/Services/SupportServices.cs`, `docs/assets/js/core/`
