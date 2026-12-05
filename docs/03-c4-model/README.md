# C4 model: architecture diagrams

The C4 model (https://c4model.com) shows the architecture as maps at different zoom levels, like street maps from country level to street level. Each level answers a different question. The diagrams in this folder are the single source: [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The runnable parts (web app, library, database, demo) and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the ERP Web App and the Browser Demo | Developers |
| 4 | [Code](04-code.md) | The domain classes of the Domain Library | Developers, where it helps |
| + | [Deployment](05-deployment.md) | Where the containers run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules used here

1. Every element shows its name, its type in brackets, its technology and a one-line responsibility.
2. Every arrow has a label that says what happens and over which protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. Names are fixed (see the list below) and used the same way in every level, in arc42, in the ADRs and in the RTM.
5. Dashed arrows and the word "planned" mark what the code does not yet do.
6. Only what the code or configuration shows is drawn.

## Fixed names

| Name | Kind | Meaning |
|------|------|---------|
| Staff | Person | Admin, Teacher, Accountant, and the Librarian, Transport Manager and HR Manager roles |
| Parent | Person | Guardian account that signs in with a mobile number |
| Student | Person | Student role |
| Visitor | Person | Anyone who opens the Browser Demo |
| School ERP | Software system | The whole system: the production app and the demo |
| ERP Web App | Container | ASP.NET MVC 5 application on .NET Framework 4.8 |
| Domain Library | Container | netstandard2.0 class library with the grading, identifier, attendance and fee rules |
| School Database | Data store | SQL Server database built from `database/schema.sql` |
| Browser Demo | Container | Static JavaScript single-page app in `docs/` |
| Browser Storage | Data store | Browser `localStorage` used by the demo |
| SMTP Relay | External system | Mail relay used for notice emails |
| Google Drive | External system | Planned off-site backup target, not wired |
| SMS Gateway | External system | Planned SMS provider, not wired |
| Google Fonts | External system | Font host used by the demo |

Evidence: `src/SchoolErp.Web/SchoolErp.Web.csproj`, `src/SchoolErp.Domain/SchoolErp.Domain.csproj`, `database/schema.sql`, `docs/index.html`, `docs/assets/js/core/store.js`
