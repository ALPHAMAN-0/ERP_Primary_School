# 8. Crosscutting concepts

These concepts apply across the production web app. The browser demo is covered at the end of this page.

## Authentication

- Forms authentication. The sign-in cookie is HTTP only, has a path, and is marked secure when `requireSSL` is true. The ticket lasts 480 minutes and the cookie is not persistent. Sources: `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/Controllers/AccountController.cs` (method `IssueAuthCookie`).
- Users sign in with a user name (staff) or a mobile number (guardians). Source: `src/SchoolErp.Web/Controllers/AccountController.cs`.
- Roles are written into the ticket at sign-in, and the app reads them back on each request. A role change takes effect at the next sign-in. See [ADR-0004](../04-adr/0004-forms-authentication-with-roles-in-ticket.md).
- A password change writes a new security stamp to the user record. No request code checks the stamp, so an existing sign-in is not ended by it (see [risks](11-risks-and-technical-debt.md), R-07).
- Sign-out signs the user out, abandons the session and writes an audit entry (`AccountController.Logout`).

## Authorisation

- A global `AuthorizeAttribute` is registered in `src/SchoolErp.Web/App_Start/AppConfig.cs` (class `FilterConfig`). Every action needs sign-in unless it opts out with `AllowAnonymous`.
- Role rules sit on the controllers, for example `Roles = "ADMIN,TEACHER"` on the exams controller and `Roles = "ADMIN"` for results publishing. The role codes are ADMIN, TEACHER, ACCOUNTANT, LIBRARIAN, TRANSPORT, PARENT and STUDENT. The HR Manager role has no web attribute.
- Module switches are enforced by `RequireModuleAttribute` on each controller. A switched-off module redirects to a page that explains it, and an admin can turn it on from there (`src/SchoolErp.Web/Filters/RequireModuleAttribute.cs`).

## Password handling

- Passwords are hashed with PBKDF2 (`Rfc2898DeriveBytes`). The class uses SHA-1 by default. The hash uses 25,000 iterations and a 16-byte salt, and is stored as iterations, salt and hash, separated by dots.
- Verification uses a constant-time comparison.
- Five wrong passwords lock the account for 15 minutes.
- A new password must have at least 8 characters.
- A comment on `HashPassword` says old hashes are upgraded at the next sign-in. The sign-in code does not do this (see [risks](11-risks-and-technical-debt.md), R-06).

Source: `src/SchoolErp.Web/Controllers/AccountController.cs`.

## Input validation

- POST actions use anti-forgery tokens (`ValidateAntiForgeryToken`), on the account, exam, fee and notice controllers.
- Services check business rules and throw with a plain message. For example, a mark outside the allowed range, or a locked exam term. The controller shows the message to the user.
- Student identifiers must match the `YYMMSSSS` format. The admission service checks the identifier that the database allocates (`src/SchoolErp.Web/Services/AdmissionService.cs`).
- Route constraints accept only eight-digit student identifiers and numeric term identifiers (`src/SchoolErp.Web/App_Start/AppConfig.cs`).
- Client-side validation is turned on in the configuration.

## Error handling

- Custom error pages are shown to remote users. Stack traces are not shown (`src/SchoolErp.Web/Web.config`).
- `Application_Error` writes unhandled exceptions to the trace log (`src/SchoolErp.Web/Global.asax.cs`).
- Business errors are shown as flash messages through `Notify` in `src/SchoolErp.Web/Controllers/BaseController.cs`.
- The nightly backup catches all errors, records the failure in the backup log and does not retry (`src/SchoolErp.Web/Services/BackupService.cs`).

## Logging and audit

- The audit log is the `AuditLog` table, written through the `Record` method of `AuditService`. It stores the acting user, an action code, the entity and details (`database/schema.sql`, `src/SchoolErp.Web/Services/SupportServices.cs`).
- Recorded actions include sign-in, sign-out, password change, admission (`admission.create`), mark save (`marks.save`), module switch (`module.enable` and `module.disable`), publishing (`exam.publish`), notice publishing, student status change, attendance save and fee collection.
- Unhandled exceptions go to the ASP.NET trace (`System.Diagnostics.Trace`). No logging framework is used.

## Persistence

- Entity Framework 6 with a context named `SchoolErpContext`. Lazy loading and proxy creation are off. Pluralised table names are off, and tables are named in the mapping (`src/SchoolErp.Web/Data/SchoolErpContext.cs`).
- Strings are Unicode (`NVARCHAR`). Money is `DECIMAL(12,2)`, and the mapping sets the precision for each decimal property (`src/SchoolErp.Web/Data/SchoolErpContext.cs`, `database/schema.sql`).
- No migrations. The schema changes by a reviewed script.
- A serializable `TransactionScope` wraps the identifier allocation and the inserts in admission (`src/SchoolErp.Web/Services/AdmissionService.cs`).
- Stored procedures do two jobs. `usp_AllocateStudentId` takes `UPDLOCK, HOLDLOCK` on the `StudentIdSequence` row for the month. `usp_ComputeTermResult` computes term results in SQL, but no C# code calls it (checked 2026-12-06; see [risks](11-risks-and-technical-debt.md), R-18). Source: `database/schema.sql`.
- The schema defines three views. Two are used by raw SQL in `src/SchoolErp.Web/Controllers/RemainingControllers.cs`: `dbo.vw_AttendanceSummary` (eligibility) and `dbo.vw_StudentLedger` (outstanding dues). `dbo.vw_ActiveStudents` is not referenced by the web code.

The entity classes are listed in `src/SchoolErp.Web/Data/Entities/Entities.cs`. The domain model is in [C4 Level 4](../03-c4-model/04-code.md).

## Time

- The web app uses UTC for audit and created-at columns. Admission dates use the server's local date (`DateTime.Now.Date`), and fee ageing uses `DateTime.Now`. The identifier month therefore depends on the server time zone (see [risks](11-risks-and-technical-debt.md), R-11).
- The browser demo reads "now" through one function in `docs/assets/js/core/clock.js`, which allows any date to be simulated.

## Internationalisation and Bangla

- The site culture is `en-GB` with UTF-8 encoding throughout (`src/SchoolErp.Web/Web.config`).
- The receipt and report card views read the English and Bangla institution names from configuration. The domain library formats Bangla numerals and dates (`src/SchoolErp.Domain/Common/BanglaFormatter.cs`, `src/SchoolErp.Web/Views/Fees/Receipt.cshtml`, `src/SchoolErp.Web/Views/Exams/ReportCard.cshtml`). Whether every Bangla figure on the report card uses the formatter was not checked.
- The admin screens are in English, following specification section 13.

## Security headers

- `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, and no `X-Powered-By` header (`src/SchoolErp.Web/Web.config`).

## Browser demo

- The demo has no server and no real authentication. A role switcher picks the persona, and the choice is saved in the demo settings in `localStorage` under `erp.settings.v1` (`docs/assets/js/core/auth.js`, `docs/assets/js/core/store.js`).
- Visitor edits are kept in `localStorage` under `erp.overlay.v1`. Reset removes that key (`docs/assets/js/core/store.js`, function `resetDemo`).
- The demo's rules are written in JavaScript in `docs/assets/js/core/domain.js` and `docs/assets/js/core/spec.js`. See [ADR-0006](../04-adr/0006-derived-data-with-write-overlay.md).

**Evidence:** `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/Controllers/AccountController.cs`, `src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/Global.asax.cs`, `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `database/schema.sql`, `docs/assets/js/core/store.js`
