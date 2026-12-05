# Project documentation index

This folder holds the architecture and requirements documentation for the
School and College ERP. It sits next to the code it describes.

**Important:** this `docs/` folder is also the live GitHub Pages site for the
browser demo. The demo files `docs/index.html`, `docs/sw.js`,
`docs/manifest.webmanifest` and `docs/assets/` live here too. Do not move or
rename them. The Markdown pages added here are documentation only and are not
part of the demo.

Documentation generated from the repository on 2026-12-05.

## What is in each folder

| Folder | What it holds | Start here |
|--------|---------------|------------|
| `docs/architecture/` | arc42 architecture documentation, one file per section (12 sections) | [architecture/README.md](architecture/README.md) |
| `docs/adr/` | Architecture Decision Records: why the system is built the way it is | [adr/README.md](adr/README.md) |
| `docs/requirements/` | Requirements traceability matrix: each requirement linked to design, code and tests | [requirements/traceability-matrix.md](requirements/traceability-matrix.md) |

## Related files outside this folder

- [README.md](../README.md) at the repository root: project overview, live demo link, build and run steps.
- [ARCHITECTURE.md](../ARCHITECTURE.md) at the repository root: short architecture notes.
- [school_college_erp_requirements.md](../school_college_erp_requirements.md): the requirements specification. Sections are cited as "spec section N".
- [CLAUDE.md](../CLAUDE.md) at the repository root: build and test commands and working notes.
- [obsidian-vault/Home.md](../obsidian-vault/Home.md): an older Obsidian vault with notes on the same system. This documentation set does not maintain it.

## Docs as code

- Documentation lives in the repository next to the code. It is Markdown, and diagrams are Mermaid.
- A change to the behaviour or structure of the code updates the matching documentation in the same pull request.
- A new architectural decision gets a new ADR in `docs/adr/`. An accepted ADR is never rewritten. If a decision changes, write a new ADR that supersedes the old one, and update the status of the old one.
- Every new requirement gets a row in `docs/requirements/traceability-matrix.md`.
- Documentation must not contain secrets. Name environment variables and configuration keys, but never their values.
- The `docs/` folder is served by GitHub Pages. Do not add front matter or template syntax to these Markdown files, and do not add an index.html file or a .nojekyll file to the folder.
