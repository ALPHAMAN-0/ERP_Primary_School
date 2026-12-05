# 8. Crosscutting concepts

These concepts apply across the production web app. The browser demo is
covered at the end of this page.

## Authentication

- Forms authentication. The sign-in cookie is HTTP only, has a path, and is
  marked secure when `requireSSL` is true. The ticket lasts 480 minutes. Source:
  `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/Controllers/AccountController.cs`.
- Users sign in with a user name (staff) or a mobile number (guardians).
  Source: `src/SchoolErp.Web/Controllers/AccountController.cs`.
- Roles are written into the ticket at sign-in. The app reads them back on each
  request. A role change takes effect at the next sign-in. See
  [ADR-0004](../adr/0004-forms-authentication-with-roles-in-ticket.md).
- A password change writes a new security stamp to the user record. No request
  code checks the stamp, so an existing sign-in is not ended by it. Source:
  `src/SchoolErp.Web/Controllers/AccountController.cs`. See [risks](11-risks-and-technical-debt.md).

## Authorisation

- A global `AuthorizeAttribute` is registered in `src/SchoolErp.Web/App_Start/AppConfig.cs`.
  Every action needs sign-in unless it opts out with `AllowAnonymous`.
- Role rules sit on the controllers, for example `Roles = "ADMIN,TEACHER"` on
  the exams controller. Admin-only actions include results publishing, module
  switches and admission.
- Module switches are enforced by `RequireModuleAttribute` on the controller.
  A switched-off module redirects to a page that explains it. An admin can turn
  it on from there. Source: `src/SchoolErp.Web/Filters/RequireModuleAttribute.cs`.

## Password handling

- Passwords are hashed with PBKDF2 (`Rfc2898DeriveBytes`). The default hash
  function of that class is SHA-1. The hash uses 25,000 iterations and a 16-byte
  salt. It is stored as iterations, salt and hash, separated by dots.
- Verification uses a constant-time comparison.
- Five wrong passwords lock the account for 15 minutes.
- The code comment says old hashes are upgraded at the next sign-in. The sign-in
  code does not do this (see [risks](11-risks-and-technical-debt.md)).
- A new password must have at least 8 characters.

Source: `src/SchoolErp.Web/Controllers/AccountController.cs`.

## Input validation

- POST actions use anti-forgery tokens (`ValidateAntiForgeryToken`), seen in the
  account and exam controllers.
- Services check business rules and throw with a plain message. For example,
  a mark outside the allowed range, or a locked exam term. The controller shows
  the message to the user.
- Student identifiers must match the `YYMMSSSS` format. The admission service
  checks this after the database allocates one (method AllocateIdentifier in AdmissionService).
- Route constraints accept only eight-digit student identifiers and numeric term
  identifiers (`src/SchoolErp.Web/App_Start/AppConfig.cs`).
- Client-side validation is turned on in the configuration.

## Error handling

- Custom error pages are shown to remote users. Stack traces are not shown.
  Source: `src/SchoolErp.Web/Web.config`.
- `Application_Error` writes unhandled exceptions to the trace log. Source:
  `src/SchoolErp.Web/Global.asax.cs`.
- Business errors are shown as flash messages through `Notify` in
  `src/SchoolErp.Web/Controllers/BaseController.cs`.
- The nightly backup catches all errors. It records the failure in the backup
  log and does not retry. Source: `src/SchoolErp.Web/Services/BackupService.cs`.

## Logging and audit

- The audit log is a database table written through the Record method of AuditService. It
  stores the acting user, an action code such as auth.login, the entity and
  details. Source: `src/SchoolErp.Web/Services/SupportServices.cs`.
- Actions that write audit entries include sign-in, sign-out, password change,
  admission, mark save and module switch.
- Unhandled exceptions go to the ASP.NET trace (System.Diagnostics.Trace).
  No logging framework is used.

## Persistence

- Entity Framework 6 with a context named `SchoolErpContext`. Lazy loading and
  proxy creation are off. Pluralised table names are off, and tables are named
  explicitly. Source: `src/SchoolErp.Web/Data/SchoolErpContext.cs`.
- Strings are Unicode (`nvarchar`). Money is `decimal(12,2)`. Source: the same
  file and `database/schema.sql`.
- No migrations. The schema changes by a reviewed script.
- Serializable transactions are used for admission. A `TransactionScope` wraps
  the identifier allocation and the inserts. Source:
  `src/SchoolErp.Web/Services/AdmissionService.cs`.
- Stored procedures do two jobs. `usp_AllocateStudentId` locks the monthly
  counter row. `usp_ComputeTermResult` computes term results in SQL. Source:
  `database/schema.sql`.

## Time

- The production web app reads time in two ways. Audit and created-at columns
  use UTC. Admission dates use the server's local date (DateTime.Now.Date)
  in `src/SchoolErp.Web/Services/AdmissionService.cs`. The identifier month
  therefore depends on the server time zone (inferred from the code).
- The browser demo reads "now" through one function in
  `docs/assets/js/core/clock.js`, which allows any date to be simulated.

## Internationalisation and Bangla

- The site culture is `en-GB` with UTF-8 encoding throughout. Source:
  `src/SchoolErp.Web/Web.config`.
- The receipt and report card views read the Bangla institution name. The
  domain library formats Bangla numerals and dates. Source:
  `src/SchoolErp.Domain/Common/BanglaFormatter.cs`, `src/SchoolErp.Web/Views/Exams/ReportCard.cshtml`.
  Whether every Bangla figure on the report card uses the formatter was not
  checked (see [risks](11-risks-and-technical-debt.md)).
- The admin screens are in English. This follows specification section 13.

## Configuration

- All settings come from `src/SchoolErp.Web/Web.config`. See
  [deployment view](07-deployment-view.md) for the key names.

## Security headers

- `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`,
  `Referrer-Policy: strict-origin-when-cross-origin`, and no `X-Powered-By`
  header. Source: `src/SchoolErp.Web/Web.config`.

## Browser demo

- The demo has no server and no real authentication. A role switcher picks the
  persona. The choice is saved in the demo settings in `localStorage`. Source:
  `docs/assets/js/core/auth.js`, `docs/assets/js/core/store.js`, `README.md`.
- Visitor edits are kept in `localStorage` under keys named in
  `docs/assets/js/core/store.js`. Reset removes the key.
- The demo's rules are written in JavaScript in `docs/assets/js/core/domain.js`
  and `docs/assets/js/core/spec.js`. See [ADR-0006](../adr/0006-derived-data-with-write-overlay.md).
