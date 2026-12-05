# C4 Level 2: Container, School ERP

This diagram zooms into the School ERP. It shows the two runnable parts, the shared rules library and the data stores. It is for technical readers.

```mermaid
flowchart TB
    staff(["<b>Staff</b><br/>[Person]"])
    parent(["<b>Parent</b><br/>[Person]"])
    student(["<b>Student</b><br/>[Person]"])
    visitor(["<b>Visitor</b><br/>[Person]"])

    subgraph boundary ["School ERP [Software System]"]
        web["<b>ERP Web App</b><br/>[Container: ASP.NET MVC 5 on .NET Framework 4.8]<br/>Runs the production system: admissions, marks, registers, fees, notices and portal"]
        domain["<b>Domain Library</b><br/>[Container: netstandard2.0 library]<br/>Grading, identifier, attendance and fee rules, with no web or database code"]
        db[("<b>School Database</b><br/>[Container: SQL Server]<br/>Students, marks, fees, audit log and Hangfire job tables")]
        demo["<b>Browser Demo</b><br/>[Container: JavaScript single-page app]<br/>Generates demo data and shows every screen for each role"]
        store[("<b>Browser Storage</b><br/>[Container: localStorage]<br/>Visitor edits and demo settings")]
    end

    smtp["<b>SMTP Relay</b><br/>[External System]<br/>Delivers notice emails"]
    drive["<b>Google Drive</b><br/>[External System, planned]<br/>Off-site backup target"]
    sms["<b>SMS Gateway</b><br/>[External System, planned]<br/>SMS provider"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Font host"]

    staff -->|"Uses the web app using<br/>[HTTPS forms]"| web
    parent -->|"Uses the web app using<br/>[HTTPS forms]"| web
    student -->|"Uses the web app using<br/>[HTTPS forms]"| web
    visitor -->|"Uses the demo using<br/>[HTTP static files]"| demo
    web -->|"Calls grading and fee rules using<br/>[assembly reference]"| domain
    web -->|"Reads and writes data using<br/>[SQL via Entity Framework 6]"| db
    web -->|"Sends notice emails using<br/>[SMTP]"| smtp
    web -.->|"Uploads backups using<br/>[planned]"| drive
    web -.->|"Sends SMS using<br/>[planned]"| sms
    demo -->|"Saves visitor edits using<br/>[localStorage]"| store
    demo -->|"Loads the font using<br/>[HTTPS]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class staff,parent,student,visitor c4person
    class web,domain,db,demo,store c4container
    class smtp,drive,sms,fonts c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| ERP Web App | Container | ASP.NET MVC 5, Razor views, .NET Framework 4.8 | Serves the production screens and calls the services |
| Domain Library | Container | netstandard2.0 | Pure rules. It is referenced by the web app and tested in a separate test project |
| School Database | Data store | SQL Server, built from `database/schema.sql` | Stores all production data. Hangfire keeps its job tables here too |
| Browser Demo | Container | JavaScript modules, no build step | Shows the system with generated data and a role switcher |
| Browser Storage | Data store | localStorage | Keeps visitor edits as a delta over the generated data |
| SMTP Relay | External system | SMTP | Relays notice emails |
| Google Drive | External system | Not wired | Planned backup target |
| SMS Gateway | External system | Not wired | Planned SMS provider |
| Google Fonts | External system | HTTPS | Serves the demo font |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Staff | ERP Web App | Uses the web app | HTTPS forms |
| Parent | ERP Web App | Views linked children's records | HTTPS forms |
| Student | ERP Web App | Views own records (partial) | HTTPS forms |
| Visitor | Browser Demo | Uses the demo | HTTP static files |
| ERP Web App | Domain Library | Calls grading and fee rules | Assembly reference |
| ERP Web App | School Database | Reads and writes data, and stores Hangfire job state | SQL through Entity Framework 6 |
| ERP Web App | SMTP Relay | Sends notice emails | SMTP |
| ERP Web App | Google Drive | Uploads backups (planned) | Not implemented |
| ERP Web App | SMS Gateway | Sends SMS (planned) | Not implemented |
| Browser Demo | Browser Storage | Saves visitor edits | localStorage |
| Browser Demo | Google Fonts | Loads the font | HTTPS |

The Domain Library is a separate project. It has no database or web code, so it can be tested on any machine. The [Domain Library tests](../05-rtm/README.md) cover its rules.

**Evidence:** `src/SchoolErp.Web/SchoolErp.Web.csproj`, `src/SchoolErp.Domain/SchoolErp.Domain.csproj`, `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `src/SchoolErp.Web/App_Start/AppConfig.cs`, `docs/assets/js/core/store.js`, `docs/index.html`
