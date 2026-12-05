# C4 Deployment: where the containers run

This diagram shows where the containers run today and where the production app is planned to run. It is for developers and operators. Only the demo hosting is fixed by the repository. The production host is named in the specification but not chosen, so its node is marked as planned.

```mermaid
flowchart TB
    subgraph devBox ["Developer Windows machine [Deployment node: msbuild, dotnet]"]
        buildWeb["<b>ERP Web App build</b><br/>[Container: ASP.NET MVC 5 build output]<br/>Built by hand with msbuild"]
        buildDomain["<b>Domain Library tests</b><br/>[Container: xUnit on net9.0]<br/>Run with dotnet test"]
    end

    subgraph hostNode ["Institution host, planned [Deployment node: ASP.NET hosting]"]
        webI["<b>ERP Web App</b><br/>[Container: ASP.NET MVC 5 on .NET Framework 4.8]<br/>Serves the production screens"]
    end

    subgraph sqlNode ["Database server [Deployment node: SQL Server 2019 or later]"]
        dbI[("<b>School Database</b><br/>[Container: SQL Server]<br/>Application and Hangfire data")]
    end

    subgraph ghNode ["GitHub Pages [Deployment node: static hosting]"]
        demoI["<b>Browser Demo</b><br/>[Container: static files from docs]<br/>Served from the main branch"]
    end

    webI -->|"Reads and writes using<br/>[SQL, connection string named SchoolErpContext]"| dbI
    buildWeb -.->|"Copied to the host (inferred)"| webI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class buildWeb,buildDomain,webI,dbI,demoI c4container
    style devBox fill:none,stroke:#444444
    style hostNode fill:none,stroke:#444444,stroke-dasharray:5 5
    style sqlNode fill:none,stroke:#444444
    style ghNode fill:none,stroke:#444444
```

## Notes

- The production host is named in the specification as a free shared ASP.NET host (`school_college_erp_requirements.md`, section 3). The repository has no host-specific deployment file, so the host node is planned, not confirmed (inferred).
- The SQL Server version comes from the header of `database/schema.sql` ("SQL Server 2019+").
- The connection string is named `SchoolErpContext` in `src/SchoolErp.Web/Web.config`. Its value is not recorded here.
- The demo is served from the `docs` folder by GitHub Pages. The repository has no workflow file that deploys it, so the publishing setting is outside the repository (inferred).
- Local demo run: `cd docs` and then `python3 -m http.server 8000` (`README.md`, `CLAUDE.md`). The demo must be served over HTTP, not opened as a file.

**Evidence:** `README.md`, `CLAUDE.md`, `database/schema.sql`, `src/SchoolErp.Web/Web.config`, `school_college_erp_requirements.md`, `docs/index.html`
