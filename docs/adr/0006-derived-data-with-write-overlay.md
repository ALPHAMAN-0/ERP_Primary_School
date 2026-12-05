# ADR-0006: Derived demo data with a write overlay

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The demo must show about 3,000 students, a year of attendance and three exam terms, all on GitHub Pages with no server (`README.md`, "Three ideas that make it work"). Storing that data as files would take tens of megabytes and a slow first paint. Visitors still need their edits to survive a reload.

## Decision
The demo computes its baseline data from a seed with a hash function, so no roster is stored. Each visitor edit is saved as a delta in `localStorage`. Reads check the delta first and fall back to the computed baseline. Reset deletes the overlay key (the key named erp overlay v1 in `docs/assets/js/core/store.js`).

## Alternatives Considered
### Alternative 1: Ship the full dataset as a file
- **Pros**: Simple to read. No hash function needed.
- **Cons**: About 900,000 attendance rows and their marks. The README puts this at tens of megabytes.
- **Why not**: Slow first paint and large downloads (`README.md`).

### Alternative 2: Store every edit in a full copy of the data
- **Pros**: One copy to read from.
- **Cons**: Each save writes the whole dataset to browser storage.
- **Why not**: The delta is small. The browser storage limit makes a full copy risky (inferred).

## Consequences
### Positive
- The demo is a few kilobytes of stored edits plus the code.
- The same student always gets the same baseline on any device.
- Reset is a single key deletion.

### Negative
- Anyone who reads the code can see how the baseline is generated.
- The baseline is not real data. It is a plausible model.

### Risks
- The demo's rules must match the production rules. There is no automated check that they do (see [ADR-0002](0002-two-runtimes-browser-twin-and-mvc-app.md)).
- The statistics the demo reports (pass rate, GPA-5 holders) depend on the seed model, not on the institution.
