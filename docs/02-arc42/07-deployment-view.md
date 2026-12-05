# 7. Deployment view

This section describes how the system is built, how it runs and how it is configured. It is based on the repository files and the README.

## Repository and publishing

- The repository is public on GitHub, and the owner commits directly to `main`.
- `docs/` is served by GitHub Pages from the main branch. It holds the live browser demo. The documentation pages in `docs/01-docs-as-code/` to `docs/05-rtm/` are published with it, so they must not break the site.
- There is no CI workflow in the repository. The repository has no `.github/workflows` folder. Builds and tests are run by hand (`src/SchoolErp.Domain.Tests` and the README commands).

## Target hosting for the production app

The specification names a free shared ASP.NET host as the production target (`school_college_erp_requirements.md`, sections 2 and 3). The free tier allows one database of up to 1 GB, 256 MB of RAM and a subdomain only. The specification notes an upgrade path to a paid tier. That path is not selected in the repository.

The repository has no host-specific deployment file: no Dockerfile, no per-environment `Web.config` transform and no deploy script. Deployment means building the web app, copying it to the host and running `database/schema.sql` on a new SQL Server database (`README.md`, "Building it").

## Build and run

| Artefact | Command (as documented) | Platform | Source |
|----------|-------------------------|----------|--------|
| Domain library | `dotnet build src/SchoolErp.Domain` | Any, netstandard2.0 | `README.md`, `CLAUDE.md` |
| Domain tests | `dotnet test src/SchoolErp.Domain.Tests` | Any, net9.0 | `README.md`, `CLAUDE.md` |
| Web app | `nuget restore src/SchoolErp.sln`, then `msbuild src/SchoolErp.Web/SchoolErp.Web.csproj /p:Configuration=Release` | Windows only | `README.md`, `CLAUDE.md` |
| Database | Run `database/schema.sql` on a new database | SQL Server 2019 or later (per the script header) | `database/schema.sql` |
| Browser demo | `cd docs`, then `python3 -m http.server 8000`, then open the local address | Any with Python 3 | `README.md`, `CLAUDE.md` |

The web app cannot be built on macOS or Linux, because System.Web cannot be restored there. The web project lists its NuGet packages in `src/SchoolErp.Web/packages.config`. The project file has a doubled-brace project GUID, which MSBuild may reject (inferred; see [risks](11-risks-and-technical-debt.md), R-02).

## Runtime topology

```mermaid
flowchart TD
    Host["Institution host, planned: ASP.NET on .NET Framework 4.8"] --> App["ERP Web App"]
    App --> Db[("School Database, SQL Server")]
    App --> Jobs["Hangfire job tables in the same database"]
    App --> Mail["SMTP relay from configuration"]
    Staging["Backup staging folder on the host"] -.-> App
    Pages["GitHub Pages from the main branch"] --> Demo["Browser Demo in docs"]
```

The full deployment diagram is in [C4 deployment](../03-c4-model/05-deployment.md).

- Hangfire stores job state in SQL Server, and the poll interval is one minute (`src/SchoolErp.Web/App_Start/AppConfig.cs`).
- Sessions are kept in process memory (`sessionState mode="InProc"`). An application pool recycle clears them (`src/SchoolErp.Web/Web.config`).
- Uploaded files are meant to live on the filesystem, not in the database. The upload path key exists, but no code reads it yet.

## Environments

Only two environments are visible in the repository: a developer machine, where the code is built and the demo is served from `docs/`, and the public GitHub Pages site for the demo. No staging or production environment for the web app is recorded.

## Configuration

The web app reads its settings from `src/SchoolErp.Web/Web.config`. The code does not read environment variables. The file states that everything an institution changes to go live is in this one file: the connection string, the mail settings and the backup credential path.

Keys in `src/SchoolErp.Web/Web.config`, by name only. Values are not recorded in the documentation.

| Key or connection name | Purpose | Read by code |
|------------------------|---------|--------------|
| `SchoolErpContext` (connection string) | SQL Server connection for Entity Framework and Hangfire | Yes |
| `Institution:Name`, `Institution:NameBn`, `Institution:Eiin` | Institution name in English and Bangla, and the EIIN code on report cards | Yes, views |
| `Sms:Provider` | Turns the SMS channel on when set | Yes |
| `Sms:ApiKey`, `Sms:SenderId` | Reserved for an SMS provider | No |
| `Backup:GoogleCredentialPath` | Credential file for off-site backup | Yes, but the upload still throws |
| `Backup:StagingPath` | Where the backup file is written before upload | Yes |
| `Backup:RetentionDays` | Days to keep backups (default 30) | Yes |
| `Storage:UploadPath`, `Storage:MaxUploadBytes` | Upload folder and size limit | No |
| `system.net` mail settings | SMTP host, port, sender, user name and password | Yes, through `SmtpClient` |
| `system.web` forms authentication | Cookie timeout (480 minutes) and HTTPS requirement | Yes, through ASP.NET |

The SMTP user name and password are empty in the committed file. Email needs a local value to send. Such values belong outside the repository.

## Security headers and errors

The web config removes the `X-Powered-By` header and sets `X-Content-Type-Options`, `X-Frame-Options` and `Referrer-Policy`. Custom errors are shown for remote users, so stack traces are not shown (`src/SchoolErp.Web/Web.config`).

## Demo hosting

The browser demo has no server code. It loads a web font from Google Fonts (`docs/index.html`). A service worker, `docs/sw.js`, caches the app shell for offline use. The demo stores visitor edits in the browser's `localStorage`.

**Evidence:** `README.md`, `CLAUDE.md`, `database/schema.sql`, `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/packages.config`, `docs/index.html`, `docs/sw.js`
