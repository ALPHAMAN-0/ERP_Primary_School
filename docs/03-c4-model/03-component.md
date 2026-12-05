# C4 Level 3: Component, ERP Web App and Browser Demo

This page zooms into the two containers that have internal structure. The ERP Web App is shown first, then the Browser Demo. Both are for developers.

## ERP Web App

Controllers take requests, call services, and return views. The services hold the workflow and call the Domain Library for the rules. The global authorisation filter and the module filter run before each action.

```mermaid
flowchart TB
    staff(["<b>Staff</b><br/>[Person]"])
    parent(["<b>Parent</b><br/>[Person]"])

    subgraph webBoundary ["ERP Web App [Container: ASP.NET MVC 5]"]
        account["<b>Account Controller</b><br/>[Component: MVC controller]<br/>Sign-in, lockout, sign-out and password change"]
        students["<b>Student Controllers</b><br/>[Component: MVC controllers]<br/>Students and Admissions screens"]
        exams["<b>Exams Controller</b><br/>[Component: MVC controller]<br/>Mark entry, tabulation, publishing and report cards"]
        attendance["<b>Attendance Controller</b><br/>[Component: MVC controller]<br/>Daily and period registers, eligibility"]
        fees["<b>Fees Controller</b><br/>[Component: MVC controller]<br/>Invoices, dues, payments and receipts"]
        notices["<b>Notices Controller</b><br/>[Component: MVC controller]<br/>Publishes notices and queues email"]
        portal["<b>Portal Controller</b><br/>[Component: MVC controller]<br/>Guardian view of linked children"]
        settings["<b>Settings and Home Controllers</b><br/>[Component: MVC controllers]<br/>Module switches and home page"]
        filters["<b>Request Filters</b><br/>[Component: MVC filters]<br/>Global sign-in check and module switch gate"]
        admission["<b>Admission Service</b><br/>[Component: C# service]<br/>Allocates identifiers and admits students in a serializable transaction"]
        examSvc["<b>Exam Service</b><br/>[Component: C# service]<br/>Saves marks, recomputes results, tabulates classes"]
        support["<b>Attendance and Fee Services</b><br/>[Component: C# services]<br/>Saves registers and computes dues"]
        notify["<b>Notification Service</b><br/>[Component: C# service]<br/>Queues messages and drains the outbound queue"]
        modaudit["<b>Module and Audit Services</b><br/>[Component: C# services]<br/>Module switches and the audit log"]
        backup["<b>Backup Service</b><br/>[Component: C# service]<br/>Native backup, compression and retention"]
        ctx["<b>Data Context</b><br/>[Component: Entity Framework 6 context]<br/>Maps the entities to the schema"]
        jobs["<b>Hangfire Jobs</b><br/>[Component: Hangfire recurring jobs]<br/>Nightly backup at 02:00 and queue drain every 15 minutes"]
        locator["<b>Service Locator</b><br/>[Component: static factory]<br/>Composition root, started by Global.asax"]
    end

    domain["<b>Domain Library</b><br/>[Container: netstandard2.0]<br/>Grading, identifier, attendance and fee rules"]
    db[("<b>School Database</b><br/>[Container: SQL Server]")]
    smtp["<b>SMTP Relay</b><br/>[External System]"]

    staff -->|"Uses screens using<br/>[HTTPS forms]"| account
    staff -->|"Uses screens using<br/>[HTTPS forms]"| students
    parent -->|"Uses the portal using<br/>[HTTPS forms]"| portal
    filters -->|"Checks sign-in and roles before"| exams
    filters -->|"Checks module switch before"| attendance
    account -->|"Checks credentials and writes role codes using"| ctx
    account -->|"Records sign-in events through"| modaudit
    students -->|"Admits students through"| admission
    exams -->|"Saves marks and tabulates through"| examSvc
    attendance -->|"Saves registers through"| support
    fees -->|"Collects payments through"| support
    notices -->|"Queues notices through"| notify
    settings -->|"Switches modules through"| modaudit
    portal -->|"Reads linked records using"| ctx
    locator -->|"Creates"| admission
    jobs -->|"Runs nightly backup through"| backup
    jobs -->|"Drains the queue through"| notify
    admission -->|"Allocates identifiers and saves using"| ctx
    examSvc -->|"Saves and reads using"| ctx
    examSvc -->|"Computes results with"| domain
    support -->|"Calculates eligibility and fines with"| domain
    backup -->|"Runs BACKUP DATABASE using<br/>[SQL]"| db
    notify -->|"Sends email using<br/>[SMTP]"| smtp
    ctx -->|"Reads and writes using<br/>[SQL via EF6]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    class domain,db c4container
    class account,students,exams,attendance,fees,notices,portal,settings,filters,admission,examSvc,support,notify,modaudit,backup,ctx,jobs,locator c4component
    class smtp c4external
    class staff,parent c4person
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Account Controller | Component | MVC controller | Sign-in with lockout, sign-out, password change | `src/SchoolErp.Web/Controllers/AccountController.cs` |
| Student Controllers | Component | MVC controllers | Students and Admissions screens | `src/SchoolErp.Web/Controllers/StudentsController.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs` |
| Exams Controller | Component | MVC controller | Marks, tabulation, publishing, report cards | `src/SchoolErp.Web/Controllers/ExamsController.cs` |
| Attendance Controller | Component | MVC controller | Registers and eligibility | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` |
| Fees Controller | Component | MVC controller | Invoices, dues, payments, receipts | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` |
| Notices Controller | Component | MVC controller | Notices and email queue | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` |
| Portal Controller | Component | MVC controller | Guardian view of linked children | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` |
| Settings and Home Controllers | Component | MVC controllers | Module switches, home page | `src/SchoolErp.Web/Controllers/RemainingControllers.cs`, `src/SchoolErp.Web/Controllers/BaseController.cs` |
| Request Filters | Component | MVC filters | Global sign-in check, module gate | `src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/Filters/RequireModuleAttribute.cs` |
| Admission Service | Component | C# service | Identifier allocation and admission | `src/SchoolErp.Web/Services/AdmissionService.cs` |
| Exam Service | Component | C# service | Marks, results, tabulation | `src/SchoolErp.Web/Services/ExamService.cs` |
| Attendance and Fee Services | Component | C# services | Registers, dues, payments | `src/SchoolErp.Web/Services/SupportServices.cs` |
| Notification Service | Component | C# service | Queue and drain | `src/SchoolErp.Web/Services/SupportServices.cs` |
| Module and Audit Services | Component | C# services | Module switches and audit log | `src/SchoolErp.Web/Services/SupportServices.cs` |
| Backup Service | Component | C# service | Backup, compression, retention | `src/SchoolErp.Web/Services/BackupService.cs` |
| Data Context | Component | Entity Framework 6 | Entity mapping | `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `src/SchoolErp.Web/Data/Entities/Entities.cs` |
| Hangfire Jobs | Component | Hangfire 1.8 | Recurring backup and queue drain | `src/SchoolErp.Web/App_Start/AppConfig.cs` |
| Service Locator | Component | Static factory | Composition root (see [ADR-0008](../04-adr/0008-manual-composition-without-di-container.md)) | `src/SchoolErp.Web/App_Start/AppConfig.cs` |

### Relationships

Arrows are shown in the diagram. The main ones are: each controller calls one service group; every service that saves data uses the Data Context; the services that compute results or dues call the Domain Library.

## Browser Demo

The demo is a set of plain ES modules with no build step. The app shell starts the router, the role switcher and the screen modules. Screen modules get their baseline from the seeded data, apply the rules in the domain module, and save visitor edits through the overlay store.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])

    subgraph demoBoundary ["Browser Demo [Container: JavaScript SPA]"]
        shell["<b>App Shell</b><br/>[Component: ES module]<br/>Boots the app and renders the page frame"]
        router["<b>Router</b><br/>[Component: ES module]<br/>Hash routing between screens"]
        roles["<b>Role Switcher</b><br/>[Component: ES module]<br/>Picks a persona for one of the eight roles"]
        clock["<b>Time Machine</b><br/>[Component: ES module]<br/>Single source of now, can simulate another date"]
        seeded["<b>Seeded Data</b><br/>[Component: ES module]<br/>Generates the roster, attendance and marks from a seed"]
        rules["<b>Domain Rules</b><br/>[Component: ES modules]<br/>GPA, identifiers, fees and dates, mirroring the C# rules"]
        facilities["<b>Facilities Rules</b><br/>[Component: ES module]<br/>Library, transport and hostel rules"]
        analytics["<b>Analytics</b><br/>[Component: ES module]<br/>Cached institution-wide figures"]
        overlay["<b>Overlay Store</b><br/>[Component: ES module]<br/>Keeps visitor edits as a delta"]
        screens["<b>Screen Modules</b><br/>[Component: ES modules]<br/>One module for each screen"]
        ui["<b>UI Templates</b><br/>[Component: ES module]<br/>Escaped templates and components"]
        offline["<b>Offline Cache</b><br/>[Component: service worker]<br/>Caches the app shell"]
    end

    storage[("<b>Browser Storage</b><br/>[Container: localStorage]")]
    fonts["<b>Google Fonts</b><br/>[External System]"]

    visitor -->|"Uses the demo using<br/>[HTTP]"| shell
    shell -->|"Routes screens through"| router
    shell -->|"Sets the persona through"| roles
    shell -->|"Loads the font using<br/>[HTTPS]"| fonts
    offline -->|"Caches the shell for"| shell
    screens -->|"Reads the baseline from"| seeded
    screens -->|"Calculates results with"| rules
    screens -->|"Applies library and hostel rules with"| facilities
    screens -->|"Saves edits through"| overlay
    screens -->|"Reads the current date from"| clock
    screens -->|"Renders with"| ui
    analytics -->|"Calculates figures with"| rules
    overlay -->|"Reads and writes using<br/>[localStorage]"| storage

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor c4person
    class shell,router,roles,clock,seeded,rules,facilities,analytics,overlay,screens,ui,offline c4component
    class storage,fonts c4external
    style demoBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| App Shell | Component | ES module | Boots the app, renders the frame | `docs/assets/js/app.js` |
| Router | Component | ES module | Hash routing | `docs/assets/js/core/router.js` |
| Role Switcher | Component | ES module | Persona choice for the eight roles, with no login | `docs/assets/js/core/auth.js` |
| Time Machine | Component | ES module | Single source of now, with a simulated date option | `docs/assets/js/core/clock.js` |
| Seeded Data | Component | ES module | Generated roster, attendance and marks | `docs/assets/js/core/data.js`, `docs/assets/js/core/rng.js`, `docs/assets/js/core/names.js` |
| Domain Rules | Component | ES modules | Demo copy of the GPA, identifier and fee rules | `docs/assets/js/core/domain.js`, `docs/assets/js/core/spec.js` |
| Facilities Rules | Component | ES module | Library, transport and hostel rules | `docs/assets/js/core/facilities.js` |
| Analytics | Component | ES module | Cached institution-wide figures | `docs/assets/js/core/analytics.js` |
| Overlay Store | Component | ES module | Visitor edits in localStorage, reset by key | `docs/assets/js/core/store.js` |
| Screen Modules | Component | ES modules | One module for each screen | `docs/assets/js/modules/` |
| UI Templates | Component | ES module | Escaped templates | `docs/assets/js/core/ui.js` |
| Offline Cache | Component | Service worker | Offline copy of the app shell | `docs/sw.js` |

**Evidence:** `src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/Global.asax.cs`, `src/SchoolErp.Web/Controllers/`, `src/SchoolErp.Web/Services/`, `src/SchoolErp.Web/Filters/RequireModuleAttribute.cs`, `docs/assets/js/`, `docs/sw.js`
