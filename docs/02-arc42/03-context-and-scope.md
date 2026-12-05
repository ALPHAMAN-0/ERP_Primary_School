# 3. Context and scope

The system sits between the people who run and use the institution and the external services it needs for email, backups and SMS. The diagrams are in [C4 Level 1](../03-c4-model/01-system-context.md).

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Staff (Admin, Teacher, Accountant, other office roles) | Admissions, registers, marks, fee payments, notices | Student lists, result sheets, report cards, receipts, dues |
| Parent | Sign-in with mobile number, then requests for linked children | Attendance percentage, dues, published results |
| Student | Sign-in (partial, see [RTM](../05-rtm/README.md), FR-24) | Own records, where a guardian link exists |
| Visitor | Clicks in the browser demo | Simulated screens with generated data, no real records |
| Institution (owner) | Decides on paid services such as an SMS gateway | Specification section 12 |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser to web app | HTTPS forms with anti-forgery tokens, Razor HTML | `src/SchoolErp.Web/Views/` |
| Web app to database | SQL through Entity Framework 6, plus two stored procedures | `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `database/schema.sql` |
| Web app to email | SMTP through `SmtpClient` with TLS enabled, server set in configuration | `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/Web.config` (`system.net` mail settings) |
| Hangfire to database | Job storage tables | `src/SchoolErp.Web/App_Start/AppConfig.cs` |
| Web app to Google Drive | Planned. The configuration key is `Backup:GoogleCredentialPath`, and the upload throws | `src/SchoolErp.Web/Services/BackupService.cs` |
| Web app to SMS gateway | Planned. The configuration key is `Sms:Provider`, and sending throws | `src/SchoolErp.Web/Services/SupportServices.cs` |
| Demo to browser storage | `localStorage` under the key `erp.overlay.v1` and the settings key `erp.settings.v1` | `docs/assets/js/core/store.js` |
| Demo to font host | HTTPS to the Google Fonts host | `docs/index.html` |

Configuration keys are named here, never their values. See [deployment view](07-deployment-view.md) for the full list.

## Scope

In scope:

- The production web app, its schema and its domain rules.
- The browser demo under `docs/`.
- Tests for the domain rules.

Out of scope for this documentation:

- The hosting provider and its control panel.
- The SQL Server instance itself.
- The Obsidian notes in `obsidian-vault/`, which are an older set of notes on the same system and are not maintained by this documentation.

**Evidence:** `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/Services/BackupService.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs`, `docs/assets/js/core/store.js`, `docs/index.html`, `school_college_erp_requirements.md` (section 12)
