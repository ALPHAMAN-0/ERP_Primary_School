# 7. Deployment view

## Repository and publishing

- The repository is public on GitHub.
- `docs/` is served by GitHub Pages from the main branch. This folder holds the
  live browser demo, and the documentation pages in `docs/architecture/`,
  `docs/adr/` and `docs/requirements/` are published with it. The demo is
  static, so nothing runs on the server.
- There is no CI workflow in the repository. No GitHub workflows folder exists
  (checked 2026-12-05). Builds and tests are run by hand.

## Target hosting for the production app

The specification names MonsterASP.NET on its free tier as the production host
(`school_college_erp_requirements.md`, sections 2 and 3). The free tier allows
one database of up to 1 GB, 256 MB of RAM, and a subdomain only. The
specification notes an upgrade path to a paid tier. That path is not selected.

The repository does not contain host-specific deployment files. There is no
Dockerfile, no per-environment Web.config transform, and no deploy script.
Deployment means copying the built application to the host and running
`database/schema.sql` on a new SQL Server database (`README.md`, "Building it").

## Build artefacts and commands

| Artefact | Build command | Platform | Source |
|----------|---------------|----------|--------|
| Domain library | `dotnet build src/SchoolErp.Domain` | Any, netstandard2.0 | `README.md` |
| Domain tests | `dotnet test src/SchoolErp.Domain.Tests` | Any, net9.0 | `README.md`, `CLAUDE.md` |
| Web app | `nuget restore src/SchoolErp.sln` then `msbuild src/SchoolErp.Web/SchoolErp.Web.csproj /p:Configuration=Release` | Windows only | `README.md`, `src/SchoolErp.Web/SchoolErp.Web.csproj` |
| Database | Run `database/schema.sql` on a new database | SQL Server 2019 or later (per the script header) | `database/schema.sql` |
| Browser demo | `cd docs` then `python3 -m http.server 8000` and open the local address | Any with Python 3 | `README.md`, `CLAUDE.md` |

The web app cannot be built on macOS or Linux. The web project lists NuGet
packages through `src/SchoolErp.Web/packages.config` and expects them in a packages folder
after `nuget restore`.

## Runtime topology

```mermaid
flowchart TD
    Host["Web host running ASP.NET on .NET Framework 4.8"] --> App["SchoolErp.Web application"]
    App --> Db[("SQL Server database")]
    App --> Jobs["Hangfire job storage in the same database"]
    App --> Mail["SMTP relay from Web.config"]
    Staging["Backup staging folder on the host"] -.-> App
    Pages["GitHub Pages from the main branch"] --> Demo["Browser demo in docs"]
```

- Hangfire stores job state in SQL Server. The poll interval is one minute.
  Source: `src/SchoolErp.Web/App_Start/AppConfig.cs`.
- Sessions are kept in process memory (`sessionState mode="InProc"`). A web
  app pool recycle clears them. Source: `src/SchoolErp.Web/Web.config`.
- Uploaded files are meant to live on the filesystem, not in the database.
  The upload path key exists, but no code reads it yet. See
  [crosscutting concepts](08-crosscutting-concepts.md).

## Configuration

The web app reads its settings from `src/SchoolErp.Web/Web.config`. The code
does not read environment variables. The file says that everything an
institution changes to go live is in this one file: the connection string,
the SMTP provider and the backup credential path.

Keys in `src/SchoolErp.Web/Web.config`, by name only. Values are not copied here.

| Key or connection name | Purpose | Read by code |
|------------------------|---------|--------------|
| `SchoolErpContext` (connection string) | SQL Server connection | Yes, EF context and Hangfire |
| `Institution:Name`, `Institution:NameBn`, `Institution:Eiin` | Institution name in Bangla and English, and the EIIN code on report cards | Yes, views |
| `Sms:Provider` | Turns the SMS channel on when set | Yes |
| `Sms:ApiKey`, `Sms:SenderId` | Reserved for an SMS provider | No |
| `Backup:GoogleCredentialPath` | Credential file for off-site backup | Yes, but the upload still throws |
| `Backup:StagingPath` | Where the backup file is written before upload | Yes |
| `Backup:RetentionDays` | Days to keep backups (default 30) | Yes |
| `Storage:UploadPath`, `Storage:MaxUploadBytes` | Upload folder and size limit | No |
| system.net mail settings | SMTP host, port, sender, user name and password | Yes, through `SmtpClient` |
| system.web forms authentication | Cookie timeout (480 minutes) and HTTPS requirement | Yes, through ASP.NET |

The SMTP user name and password are empty in the committed file. Email needs a
local value to send. Keep such values out of the repository and out of the
documentation.

## Security headers and errors

The web config removes the `X-Powered-By` header and sets
`X-Content-Type-Options`, `X-Frame-Options` and `Referrer-Policy`. Custom errors
are shown for remote users, so stack traces are not shown on the public
site. Source: `src/SchoolErp.Web/Web.config`.

## Demo hosting

The browser demo has no server code. It loads a web font from Google Fonts
(`docs/index.html`). A service worker, `docs/sw.js`, caches the app shell for
offline use. The demo uses the browser's `localStorage` for visitor edits.
