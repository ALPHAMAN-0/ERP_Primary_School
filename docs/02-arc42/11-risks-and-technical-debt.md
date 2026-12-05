# 11. Risks and technical debt

Each item was seen in the code, configuration or documentation, and checked against the repository on 2026-12-06. Each has a suggested mitigation. Items are grouped by how much they matter to the institution, and the most serious come first within each group.

## High

### R-01: Off-site backup never completes

- **Evidence**: `UploadOffsite` in `src/SchoolErp.Web/Services/BackupService.cs` always throws. It throws `NotSupportedException` when no credential path is set, and `NotImplementedException` when one is set. So every nightly run ends with status Failed. The local staging file is deleted in the `finally` block.
- **Impact**: The institution has no off-site copy of its data, which the specification (section 15) requires.
- **Mitigation**: Implement the Google Drive upload, or another off-site target, before relying on backups. Until then, export the database by hand on a schedule and keep the copies off the host. Alert on any Failed row in the backup log.

### R-02: The web app has never been built, and the schema has never run

- **Evidence**: `README.md` ("Known limits") and `CLAUDE.md` say the web project has never been compiled and `database/schema.sql` has never been executed. The project file writes the `SchoolErp.Domain` project reference GUID with doubled braces (`src/SchoolErp.Web/SchoolErp.Web.csproj`), which MSBuild may reject (inferred).
- **Impact**: The first Windows build and the first database run may fail. The stored procedures that guard identifiers and results are unverified.
- **Mitigation**: Do the first Windows build and a run against a SQL Server test database early. Fix the project reference. Add tests for the services and the two procedures.

### R-03: Results can be saved in two steps, not one

- **Evidence**: `SaveMarks` in `src/SchoolErp.Web/Services/ExamService.cs` calls `SaveChanges` once for the marks and again after recomputing results. A comment in the method says the results are written "in the same transaction as the marks". No transaction scope is opened in that method.
- **Impact**: If the second save fails, the marks are saved but the stored results are stale. A tabulation can then show results that do not match the marks.
- **Mitigation**: Wrap the marks write and the result writes in one `TransactionScope`, or recompute on read. Correct the comment to match.

### R-04: Automated tests cover only the domain library

- **Evidence**: `src/SchoolErp.Domain.Tests` has 57 `[Fact]` and `[Theory]` declarations in two files. There are no tests for the web app, the services, the controllers, the schema or the browser demo. `README.md` reports 99 tests and two browser test suites (91 assertions and 168 checks). The browser test files are not in the repository.
- **Impact**: Most of the system has no automated check. The counts in the README cannot be checked from the repository. Theory cases explain part of the gap between 57 declarations and 99 tests (inferred).
- **Mitigation**: Add service-level tests with an in-memory or test database. Add the browser test files, or remove the claims about them. Correct the test count in the README once it is checked.

## Medium

### R-05: Business rules exist in three places with no drift check

- **Evidence**: The rules are in C# (`src/SchoolErp.Domain`), in T-SQL (`usp_ComputeTermResult` in `database/schema.sql`) and in JavaScript (`docs/assets/js/core/domain.js`). No test compares them.
- **Impact**: A change in one place can leave the others wrong. The institution could see different results in the demo and in production.
- **Mitigation**: Write a shared set of test cases (inputs and expected outputs) that each runtime must pass, and run it in each runtime's test suite.

### R-06: Password hashes are not upgraded on sign-in

- **Evidence**: The comment on `HashPassword` in `src/SchoolErp.Web/Controllers/AccountController.cs` says old hashes are upgraded on the next sign-in. The sign-in code verifies the hash but never rewrites it.
- **Impact**: Passwords stay at the original iteration count (25,000 PBKDF2 with SHA-1).
- **Mitigation**: Rewrite the hash after a successful sign-in when the iteration count is lower than the current value, or correct the comment. Consider a stronger hash function at the same time.

### R-07: A password change does not end existing sessions

- **Evidence**: The `ChangePassword` action in `src/SchoolErp.Web/Controllers/AccountController.cs` writes a new security stamp. No request code compares the stamp. The comment in `src/SchoolErp.Web/Global.asax.cs` says the stamp is rotated when roles change, and that rotation is not checked anywhere.
- **Impact**: An old sign-in cookie stays valid after a password change, for up to 480 minutes.
- **Mitigation**: Store the stamp in the ticket at sign-in, and compare it with the user record in `Application_PostAuthenticateRequest`. This is a small change.

### R-08: Guardian verification is not implemented

- **Evidence**: `IsVerified` is set to false when a guardian is created (`src/SchoolErp.Web/Services/AdmissionService.cs`). No code sets it to true (`src/SchoolErp.Web/Data/Entities/Entities.cs` defines the field only).
- **Impact**: The specification (section 10) requires a verification step before a guardian account is linked. Nothing enforces it.
- **Mitigation**: Add a verification step, or record in the requirements that it is deferred.

### R-09: The upload settings are unused

- **Evidence**: `Storage:UploadPath` and `Storage:MaxUploadBytes` are set in `src/SchoolErp.Web/Web.config`. No code reads them, and no upload handler exists.
- **Impact**: Photos and admission documents (specification section 14) cannot be stored.
- **Mitigation**: Build the upload handler with the size limit and a path outside the web root, or remove the settings until it exists.

### R-10: SMS settings can cause failed messages

- **Evidence**: `SmsGatewayConfigured` is true when `Sms:Provider` is set. The SMS send method throws `NotSupportedException` because no provider is wired (`src/SchoolErp.Web/Services/SupportServices.cs`). The drain catches the error, retries up to five times and then marks the message Failed.
- **Impact**: Setting the provider key without the code leads to failed messages, not held ones.
- **Mitigation**: Leave the key empty until a provider is implemented, or make the SMS path refuse to run without a provider.

### R-11: Admission uses server local time

- **Evidence**: `AdmissionService.Admit` sets the admission date with `DateTime.Now.Date` (`src/SchoolErp.Web/Services/AdmissionService.cs`). Other timestamps use UTC.
- **Impact**: The identifier month depends on the server's time zone (inferred). A wrong time zone puts an admission in the wrong month's sequence.
- **Mitigation**: Use an explicit time zone for the institution, as the backup schedule already does with Bangladesh Standard Time, when computing the admission date.

### R-17: Sign-in reveals which accounts exist once they are locked

- **Evidence**: `Login` in `src/SchoolErp.Web/Controllers/AccountController.cs` returns the generic failure message when no user matches. It returns a different message, with the unlock time, only when a matching user is locked. An attacker can therefore find a registered user name or mobile number by making five failures and then seeing the locked message.
- **Impact**: The guardian phone numbers are guessable (`src/SchoolErp.Web/Controllers/AccountController.cs` comment), so this is an account enumeration path. The lock also lets an attacker lock a guardian out for 15 minutes.
- **Mitigation**: Return the same message whether or not the account is locked, and log the lock event instead.

### R-18: The term-result procedure is not called by the code

- **Evidence**: `usp_ComputeTermResult` is defined in `database/schema.sql`. No C# code calls it: `src/SchoolErp.Web/Services/ExamService.cs` recomputes results in C# through the domain library. The comments in `ExamService.cs` and `ResultCalculator.cs` describe the procedure as a bulk-run alternative. [ADR-0005](../04-adr/0005-database-first-ef6-with-sql-procedures.md) lists it as a decision.
- **Impact**: The SQL copy of the result rule is untested and unused. It can drift from the C# rule without any effect being seen, or be relied on by a bulk job that does not exist.
- **Mitigation**: Remove the procedure, or add the bulk run that calls it and test both paths against the same cases (see R-05).

## Low

### R-12: The free host limits the design

- **Evidence**: The specification (sections 3 and 17) notes 256 MB of RAM, no uptime guarantee and no custom domain. Sessions are kept in memory (`sessionState mode="InProc"` in `src/SchoolErp.Web/Web.config`), so a pool recycle signs everyone out.
- **Impact**: Slow pages or sign-outs on results day. Outages the institution cannot control.
- **Mitigation**: Move session state to SQL Server if sign-outs become a problem. Plan the upgrade path noted in the specification. Load-test the results pages before results day.

### R-13: Comments and the README contradict the code in places

- **Evidence**:
  - The comment on `BaseController` in `src/SchoolErp.Web/Controllers/BaseController.cs` and the comment in `src/SchoolErp.Web/App_Start/AppConfig.cs` say "fourteen controllers". The code has ten (`src/SchoolErp.Web/Controllers/`).
  - The comment in `src/SchoolErp.Web/Services/BackupService.cs` points to a section "What is deliberately absent" in `ARCHITECTURE.md`. That section does not exist.
  - `README.md` says production uses ASP.NET Identity. The code uses its own user tables and forms authentication, and `src/SchoolErp.Web/packages.config` has no Identity package.
  - The header of `database/schema.sql` says a `seed.sql` file holds the reference data. No seed script is in the repository.
- **Impact**: Reviewers may trust the wrong statement.
- **Mitigation**: Correct the comments and the README when touching these files.

### R-14: Two copies of the notes can drift

- **Evidence**: `obsidian-vault/` holds an older set of notes on the same system.
- **Impact**: The notes may describe behaviour that the code no longer has.
- **Mitigation**: Decide which set is the source of truth. Retire or update the other.

### R-15: The public demo shows no real login

- **Evidence**: `docs/assets/js/core/auth.js` lets a visitor pick any role. `README.md` says there are no credentials.
- **Impact**: None for the institution's data, which is not in the demo. Visitors may misread the role switcher as access control.
- **Mitigation**: Keep the notice on the demo page. Do not reuse demo code for real access control.

### R-16: The demo loads a web font from an external host

- **Evidence**: `docs/index.html` loads a font from Google Fonts.
- **Impact**: The demo makes a request to a third party when it opens. This is low risk.
- **Mitigation**: Host the font with the demo if the external request is not wanted.

### R-19: The repository history contains injected code from a past compromise

- **Evidence**: Commit `430b0a1` removed hidden code from `docs/assets/js/modules/admissions.js`. Commit `90d78f8` removed a VS Code auto-run task, a font payload and loaders from `package.json`-linked files. A read-only search of the tracked files on 2026-12-06 found no remaining matches for the patterns it checked (`createRequire`, `child_process`, `eval(`, `new Function`, `atob(`, auto-run tasks).
- **Impact**: The current tree looks clean, but the history contains code that ran when the files were loaded. Anyone who cloned the repository before those commits may have been affected.
- **Mitigation**: Review the whole history before relying on an older clone. Keep the repository under the checks the owner already uses. Re-run the search after each merge.

### R-20: The student role has no portal access

- **Evidence**: `PortalController.Index` in `src/SchoolErp.Web/Controllers/RemainingControllers.cs` looks up children by `Guardian.UserId` only. A signed-in Student account has no guardian record, so it receives the "no children linked" page (inferred from the code read).
- **Impact**: Students cannot see their own results or attendance in the web app. This is part of the specification's parent and student access.
- **Mitigation**: Link a student account to its own student record and show that record in the portal.

**Evidence:** `src/SchoolErp.Web/`, `database/schema.sql`, `docs/assets/js/core/`, `README.md`, `CLAUDE.md`, `ARCHITECTURE.md`, `school_college_erp_requirements.md`, `git log`
