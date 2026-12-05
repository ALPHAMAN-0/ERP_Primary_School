# Docs as Code: how this documentation is maintained

This documentation is treated like code. It lives in this repository next to the code it describes, is written in Markdown with Mermaid diagrams, is versioned by git, and changes in the same commit as the code it describes. The owner commits straight to `main`, so there is no separate review step unless a pull request is opened for a larger change.

## Principles

1. **Same repository, same commit.** A code change that changes behaviour, structure or a decision updates the docs in the same commit (or pull request).
2. **Plain text only.** Markdown for text, Mermaid for diagrams. No Word files and no images of diagrams that cannot be edited.
3. **Single source of truth.** Each fact lives in one place and is linked from elsewhere. Diagrams live in [03-c4-model](../03-c4-model/README.md); arc42 links to them instead of copying them.
4. **Decisions are history.** An accepted ADR is never rewritten. A new decision supersedes it.
5. **Traceable requirements.** Every requirement has an ID in the [RTM](../05-rtm/README.md), and that ID never changes or gets reused.
6. **Reviewed like code.** Documentation changes get the same care as code changes.
7. **Truthful and current.** Docs describe the code as it is. Anything inferred is marked `(inferred)`. Outdated docs are a bug.
8. **No secrets.** Docs name configuration keys and environment variables, never their values.

## Where things live

| Folder | Pillar | Contents |
|--------|--------|----------|
| [02-arc42](../02-arc42/README.md) | arc42 | The full architecture in 12 sections |
| [03-c4-model](../03-c4-model/README.md) | C4 model | System context, container, component, code and deployment diagrams |
| [04-adr](../04-adr/README.md) | ADR (MADR) | One file per architectural decision |
| [05-rtm](../05-rtm/README.md) | RTM | Requirements traceability matrix |

The `docs/` folder is also the GitHub Pages site for the browser demo. The files `docs/index.html`, `docs/sw.js`, `docs/manifest.webmanifest` and `docs/assets/` belong to the demo. Do not move, rename or edit them when working on documentation. Do not add a `.nojekyll` file or front matter to these Markdown pages.

## When code changes, update the docs

| Change in the code | Update |
|--------------------|--------|
| New feature or user-visible behaviour | RTM: new row. arc42 §6 if it adds an important flow. |
| Feature removed | RTM: status `Removed` (keep the row). Remove it from arc42 and C4. |
| New or changed test | RTM: Verification column. |
| New framework, library, database or service | New ADR. arc42 §4. C4 Level 2. |
| New external system or API | C4 Level 1. arc42 §3. |
| New module, layer or major component | C4 Level 3. arc42 §5. |
| New entity or schema change | C4 Level 4 (domain model), arc42 §8 persistence. |
| Deployment, hosting or configuration key change | arc42 §7. C4 deployment diagram. |
| Authentication, logging, error-handling or validation change | arc42 §8. |
| New risk or shortcut taken | arc42 §11. |
| New domain term | arc42 §12 glossary. |

## Workflow

1. Change the code and the affected docs (table above) together.
2. For an architectural decision, copy [`../04-adr/template.md`](../04-adr/template.md) to the next free number, set `status: proposed`, and include it in the same commit as the code change.
3. Set the ADR to `accepted` when the change is on `main`, and add its row to the [ADR index](../04-adr/README.md) and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. Where a larger change goes through a pull request instead, the same rule applies: the code and the docs are in that one pull request.

## Writing an ADR

- Write one when a decision is hard to reverse, affects structure or quality, or someone will later ask "why did we do it this way?".
- File name: `NNNN-short-title-in-kebab-case.md`, next free number, never reused.
- Use the MADR template. Keep it readable in about two minutes.
- Status flow: `proposed` → `accepted` (or `rejected`) → later `deprecated` or `superseded by ADR-NNNN`.
- Never edit the content of an accepted ADR. Write a new one and mark the old one superseded.

## Updating the RTM

- New requirement: a new row with the next free `FR-` or `NFR-` number.
- Fill Design (arc42 or ADR link), Implementation (source paths) and Verification (test paths, or the plain words None (no automated test), without backticks).
- Status: `Implemented`, `Partial`, `Not implemented`, `Unverified` or `Removed`. Put the reason in the Gaps section, not in the status cell.
- Update the coverage summary and the gaps list.

## Diagrams

- Mermaid code blocks only, so diagrams render on GitHub and show diffs in review.
- Follow the C4 notation in [03-c4-model](../03-c4-model/README.md): every box has a name, type, technology and one-line responsibility, and every arrow has a label.
- Use the same names for the same things in every diagram and page. The fixed names are listed in the C4 README.

## Style guide

- Plain English, short sentences, present tense.
- Relative links between docs files. Repository paths in backticks, for example `src/SchoolErp.Web/Web.config`.
- Mark anything not confirmed by code or a document as `(inferred)`.
- No secrets, personal names, private emails or phone numbers. Use roles.
- If a section does not apply, write `Not applicable:` and the reason.

## Review checklist

- [ ] Docs affected by this change are updated (see the table above).
- [ ] A new decision has a new ADR; no accepted ADR was rewritten.
- [ ] New or changed requirements are in the RTM with code and test paths.
- [ ] Diagrams still match the code; names are consistent.
- [ ] All links work and all paths in the RTM exist.
- [ ] No secrets or personal data.

## Automated checks

The repository runs no documentation checks in CI. The documentation checker used to write these pages can be run by hand:

```bash
python3 -I <skill folder>/scripts/check_docs.py <repository root>
```

It checks the required files, the arc42 sections, the C4 pages, the MADR sections and statuses, the ADR index, the RTM rows and paths, relative links, Mermaid diagram types, leftover placeholders, and secrets and email addresses. Other optional tools that fit this setup:

| Check | Tool | Command |
|-------|------|---------|
| Markdown style | markdownlint-cli2 | `npx markdownlint-cli2 "docs/**/*.md"` |
| Broken links | lychee | `lychee docs/` |
| Diagram syntax | mermaid-cli | `npx -p @mermaid-js/mermaid-cli mmdc -i <file>.md -o <out>.md` |
| Leaked secrets | gitleaks | `gitleaks dir docs` |
