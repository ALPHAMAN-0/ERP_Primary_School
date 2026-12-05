---
status: accepted
date: 2026-08-12
decision-makers: project maintainers
---

# Database-first EF6 with SQL procedures

## Context and Problem Statement

The specification requires SQL Server and Entity Framework 6 (`school_college_erp_requirements.md`, section 2). The host allows one database and has no automatic backups (section 3). A schema change should be a reviewed step, not something that happens at application start. Two parts of the system need strict guarantees: student identifiers must never repeat, and a class's results must come from one consistent set of marks. How should the schema and the data access be managed?

## Decision Drivers

* One database and no automatic backups on the target host
* Schema changes must be reviewed, not applied at start-up
* Student identifiers must never repeat, even under concurrent admissions

## Considered Options

* Database-first: `database/schema.sql` is the authority, EF6 maps to it by hand, with stored procedures for identifiers and results
* Code-first EF6 with migrations
* Read, increment and write the identifier in C#

## Decision Outcome

Chosen option: "Database-first, with `database/schema.sql` as the authority and stored procedures for identifiers and results", because a schema change is a reviewed script and the database itself locks the identifier counter during admission.

### Consequences

* Good, because the database enforces the identifier rule. The identifier is the primary key of the students table (`src/SchoolErp.Domain/Identity/StudentIdentifier.cs` and `database/schema.sql`).
* Good, because schema changes are reviewed as SQL.
* Bad, because mapping and schema can drift. The EF context comment says the mapping "matches it exactly rather than generating it". No test checks this.
* Bad, because the rules exist in three places: C#, SQL and JavaScript.
* Bad, because no C# code calls the term-result procedure `usp_ComputeTermResult` (checked 2026-12-06). It exists in the schema and is referenced only in comments, so the SQL copy of the result rule is unused by the running code.

### Confirmation

`database/schema.sql` defines `dbo.usp_AllocateStudentId` (with `UPDLOCK, HOLDLOCK` on `dbo.StudentIdSequence`) and `dbo.usp_ComputeTermResult`. `src/SchoolErp.Web/Services/AdmissionService.cs` calls `usp_AllocateStudentId`. `src/SchoolErp.Web/Data/SchoolErpContext.cs` turns off migrations-style behaviour: lazy loading and proxy creation are off, and the mapping is written by hand.

## Pros and Cons of the Options

### Code-first EF6 with migrations

* Good, because schema changes are generated from the classes.
* Bad, because a migration can run at start-up. The comment in `src/SchoolErp.Web/Data/SchoolErpContext.cs` rejects this for a host with one database and no backup.

### Read, increment and write the identifier in C#

* Good, because the code is simple and has no stored procedure.
* Bad, because two clerks admitting at the same moment can get the same number. The comment in `src/SchoolErp.Web/Services/AdmissionService.cs` says a read-then-write leaves that race open.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `database/schema.sql`, `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `src/SchoolErp.Web/Services/AdmissionService.cs`, `src/SchoolErp.Domain/Identity/StudentIdentifier.cs`. The original decision date is the first commit that added the schema (2026-08-12). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risks found on 2026-12-06:

* The schema has never been run against SQL Server (`README.md`, "Known limits"). The stored procedures are unverified.
* The result path in C# and the T-SQL procedure must agree. No test checks this.
