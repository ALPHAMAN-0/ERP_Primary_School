---
status: accepted
date: 2026-08-12
decision-makers: project maintainers
---

# Derived demo data with a write overlay

## Context and Problem Statement

The demo must show about 3,000 students, a year of attendance and three exam terms, all on GitHub Pages with no server (`README.md`, "Three ideas that make it work"). Storing that data as files would take tens of megabytes and a slow first paint. Visitors still need their edits to survive a reload. How should the demo hold its data?

## Decision Drivers

* No server, so all data lives in the browser or in static files
* Small first download and fast first paint
* Visitor edits must survive a reload

## Considered Options

* Ship the full dataset as a file
* Compute the baseline from a seed and keep visitor edits as a delta
* Store every edit in a full copy of the data

## Decision Outcome

Chosen option: "Compute the baseline from a seed and keep visitor edits as a delta", because no roster is stored, the same student gets the same baseline on any device, and the stored edits stay a few kilobytes.

### Consequences

* Good, because the demo stores a few kilobytes of edits plus the code.
* Good, because the same student always gets the same baseline on any device.
* Good, because reset is a single key deletion.
* Bad, because anyone who reads the code can see how the baseline is generated.
* Bad, because the baseline is not real data. It is a plausible model.

### Confirmation

`docs/assets/js/core/store.js` keeps the overlay under the key `erp.overlay.v1` and reads it before the generated baseline. Its function `resetDemo` removes that key. `docs/assets/js/core/data.js` generates the baseline.

## Pros and Cons of the Options

### Ship the full dataset as a file

* Good, because it is simple to read and needs no hash function.
* Bad, because it is about 900,000 attendance rows and their marks, which the README puts at tens of megabytes. That means a slow first paint.

### Store every edit in a full copy of the data

* Good, because there is one copy to read from.
* Bad, because each save writes the whole dataset to browser storage, and the browser storage limit makes that risky (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/assets/js/core/store.js`, `docs/assets/js/core/data.js`, `README.md`. The original decision date is the first commit that added the demo code (2026-08-12). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risks found on 2026-12-06:

* The demo's rules must match the production rules. No automated check does this (see [ADR-0002](0002-two-runtimes-browser-twin-and-mvc-app.md)).
* The statistics the demo reports, such as pass rate and GPA-5 holders, depend on the seed model, not on the institution.
