---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The reasons behind the current design are spread across code comments, the README, the root ARCHITECTURE.md and the requirements specification. They are easy to lose, and the code contains places where the stated reasoning and the actual code differ. How should architectural decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must sit in the repository, next to the code they describe
* Each decision needs its options and its reasons, not only the result
* Decisions need a status and a number so they can be superseded

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed in pull requests with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

The [ADR index](README.md) lists every record, and [arc42 section 9](../02-arc42/09-architecture-decisions.md) links to each one. A change to the architecture comes with a new ADR in the same commit (or pull request) as the code change.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short and widely known.
* Bad, because it has no standard place for options and their pros and cons (inferred).

### Keep the reasoning in code comments only

* Good, because the reasoning sits next to the code it explains.
* Bad, because comments do not list the options that were rejected, and the same decision spans C#, JavaScript and SQL (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/04-adr/`, `docs/02-arc42/09-architecture-decisions.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The date is the first commit that added `docs/adr/`; the decision to keep records was not dated separately in git.

See the [ADR index](README.md). MADR: https://adr.github.io/madr/
