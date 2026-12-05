# ADR-0005: Database-first EF6 with SQL procedures

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The specification requires SQL Server and Entity Framework 6 (`school_college_erp_requirements.md`, section 2). The host allows one database and has no automatic backups (section 3). A schema change should be a reviewed step, not something that happens at application start. Two parts of the system need strict guarantees: student identifiers must never repeat, and a class's results must come from one consistent set of marks.

## Decision
The file `database/schema.sql` is the authority for the schema. The EF6 context maps to it by hand, and migrations are not enabled. Two operations are stored procedures: `usp_AllocateStudentId` allocates identifiers with row locks, and `usp_ComputeTermResult` computes term results in SQL for bulk runs.

## Alternatives Considered
### Alternative 1: Code-first EF6 with migrations
- **Pros**: Schema changes are generated from the classes.
- **Cons**: A migration can run at start-up. The code comment rejects this for a host with one database and no backup (`src/SchoolErp.Web/Data/SchoolErpContext.cs`).
- **Why not**: The comment says a schema change should be a reviewed script.

### Alternative 2: Read, increment and write the identifier in C#
- **Pros**: Simple code, no stored procedure.
- **Cons**: Two clerks admitting at the same moment can get the same number.
- **Why not**: The comment in `src/SchoolErp.Web/Services/AdmissionService.cs` says a read-then-write leaves that race open.

## Consequences
### Positive
- The database enforces the identifier rule. The identifier is the primary key of the students table (`src/SchoolErp.Domain/Identity/StudentIdentifier.cs` comment).
- Schema changes are reviewed as SQL.

### Negative
- Mapping and schema can drift. The EF context comment says the mapping "matches it exactly rather than generating it". No test checks this.
- The rules now exist in three places: C#, SQL and JavaScript.

### Risks
- The schema has never been run against SQL Server (`README.md`, "Known limits"). The stored procedures are unverified.
- The result path in C# and the T-SQL procedure must agree. No test checks this.
