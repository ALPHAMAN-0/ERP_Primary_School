# 3. Context and scope

## Business context

The institution's staff, parents and students use the system. Office staff
enter data. Parents and students read results, attendance and dues.

| Partner | Exchange | Status in code |
|---------|----------|----------------|
| Staff (Admin, Teacher, Accountant) | Use the web app to admit students, take attendance, enter marks and collect fees | Implemented in `src/SchoolErp.Web` |
| Parents and students | Sign in to the parent portal and read their children's records | Implemented in `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`PortalController`) |
| Visitors to the public demo | Use the browser demo with a role switcher and no login | Implemented in `docs/` |
| Institution (owner) | Decides on paid services such as an SMS gateway | Specification section 12 |

## Technical context

The production system depends on a SQL Server database, an SMTP relay for
email, and (planned) a Google Drive account for off-site backups. The browser
demo depends only on the visitor's browser. It loads a web font from Google
Fonts, as set in `docs/index.html`.

```mermaid
flowchart LR
    Staff["Staff browser"] -->|"HTTPS forms"| Web["SchoolErp.Web (ASP.NET MVC 5)"]
    Parent["Parent or student browser"] -->|"HTTPS forms"| Web
    Web -->|"Entity Framework 6"| Db[("SQL Server database")]
    Web -->|"Hangfire job storage"| Db
    Web -->|"SMTP, configured in Web.config"| Smtp["SMTP relay"]
    Web -.->|"planned, not wired"| Drive["Google Drive backup"]
    Web -.->|"planned, not wired"| Sms["SMS gateway"]
    Visitor["Visitor browser"] -->|"static files"| Demo["Browser demo in docs"]
```

The dotted lines are not implemented. In the backup job, the upload step throws
an error (see [risks](11-risks-and-technical-debt.md)). The SMS path has a queue
but no provider call.

## Scope

In scope:

- The production web app, its schema, and its domain rules.
- The browser demo under `docs/`.
- Tests for the domain rules.

Out of scope for this documentation:

- The hosting provider and its control panel.
- The SQL Server instance itself.
- The Obsidian vault in `obsidian-vault/`, which is an older set of notes.

## Interfaces

| Interface | Protocol or format | Where |
|-----------|--------------------|-------|
| Browser to web app | HTTP forms with anti-forgery tokens, Razor HTML | `src/SchoolErp.Web/Views/` |
| Web app to database | SQL through Entity Framework 6, plus two stored procedures | `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `database/schema.sql` |
| Web app to email | SMTP through System.Net.Mail | `src/SchoolErp.Web/Services/SupportServices.cs` |
| Hangfire to database | Job storage tables | `src/SchoolErp.Web/App_Start/AppConfig.cs` |
| Browser demo storage | Browser `localStorage` under the keys in `docs/assets/js/core/store.js` | `docs/assets/js/core/store.js` |
