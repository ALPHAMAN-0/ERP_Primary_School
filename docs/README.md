# School and College ERP: documentation

The School and College ERP is a management system for one institution: admissions, attendance, exams and results, fees, notices and a parent portal. The production app is ASP.NET MVC 5 on .NET Framework 4.8 with SQL Server. A static browser demo with generated data runs from this `docs/` folder.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) and [arc42 §11 Risks](02-arc42/11-risks-and-technical-debt.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

The files below are the project's own, not documentation. They are listed here and were not changed.

- [README.md](../README.md) at the repository root: project overview, build steps and known limits (outside this folder).
- [ARCHITECTURE.md](../ARCHITECTURE.md) at the repository root: short architecture notes.
- [school_college_erp_requirements.md](../school_college_erp_requirements.md): the requirements specification. Sections are cited as "spec section N".
- [CLAUDE.md](../CLAUDE.md) at the repository root: build and test commands and working notes.
- [obsidian-vault/](../obsidian-vault/): an older set of notes on the same system. This documentation does not maintain it.
- GitHub Pages site files, which are the browser demo and are not documentation: [index.html](index.html), [sw.js](sw.js), [manifest.webmanifest](manifest.webmanifest), and the folder [assets/](assets/) (`assets/css/`, `assets/js/` with `core/` and `modules/`).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `5273628` | Whole repository: migrated the earlier layout to the five pillars, converted the ADRs to MADR, added ADR-0007 and ADR-0008, added the C4 model, and added RTM rows FR-24 and FR-25 |
| 2026-12-05 | `5273628` | First version of the arc42, ADR and RTM documents, in the earlier layout |
