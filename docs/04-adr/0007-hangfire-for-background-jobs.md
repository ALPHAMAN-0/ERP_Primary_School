---
status: accepted
date: 2026-08-12
decision-makers: project maintainers
---

# Hangfire on SQL Server for background jobs

## Context and Problem Statement

The application has two recurring jobs: a nightly database backup at 02:00 Bangladesh time, and a drain of the outbound notification queue every 15 minutes (`src/SchoolErp.Web/App_Start/AppConfig.cs`). The host has 256 MB of RAM and one database (`school_college_erp_requirements.md`, section 3). Where should the schedule and its state live?

## Decision Drivers

* Two recurring jobs, both light
* One database on the target host, and no extra service to run
* Job state must survive an application pool recycle

## Considered Options

* Hangfire with SQL Server job storage in the same database
* A scheduled task outside the application (inferred)
* A timer inside the application process (inferred)

## Decision Outcome

Chosen option: "Hangfire with SQL Server job storage in the same database", because it runs the two recurring jobs from the application, keeps their state in the database the host already has, and needs no second service.

### Consequences

* Good, because the schedule is code in `HangfireConfig` and needs no separate host setup.
* Good, because job state is stored in SQL Server, not in process memory.
* Bad, because Hangfire tables are added to the single database, which the host limits to 1 GB.
* Bad, because the poll interval is set to one minute to keep the host quiet. Jobs therefore start up to a minute late.

### Confirmation

`src/SchoolErp.Web/packages.config` lists `Hangfire.Core` and `Hangfire.SqlServer` version 1.8.14. `src/SchoolErp.Web/App_Start/AppConfig.cs` (class `HangfireConfig`) registers `nightly-backup` at `0 2 * * *` and `drain-notifications` at `*/15 * * * *`, both in the Bangladesh Standard Time zone.

## Pros and Cons of the Options

### A scheduled task outside the application

* Good, because the job would run even when the application is stopped (inferred).
* Bad, because it is a second system to set up on a shared host, and the code does not record a reason for not choosing it.

### A timer inside the application process

* Good, because it needs no package.
* Bad, because the timer stops when the application pool recycles, and nothing records whether a run happened (inferred).

## More Information

Written on 2026-12-06 from the code. Evidence: `src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/packages.config`, `src/SchoolErp.Web/Services/BackupService.cs`, `src/SchoolErp.Web/Services/SupportServices.cs`. The first commit that added the job code is 2026-08-12. The original reasoning was not recorded; points marked (inferred) are reconstructed.
