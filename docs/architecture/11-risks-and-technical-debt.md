# 11. Risks and technical debt

Each item below was seen in the code, configuration or documentation. Each has a
suggested mitigation. Items are grouped by how much they matter to the institution.
The most serious come first.

## High

### R-01: Off-site backup never completes

- **Evidence**: `UploadOffsite` in `src/SchoolErp.Web/Services/BackupService.cs`
  always throws. It throws `NotSupportedException` when no credential path is set,
  and `NotImplementedException` when one is set. So every nightly run ends with
  status Failed. The local staging file is deleted in the `finally` block.
- **Impact**: The institution has no off-site copy of its data. The specification
  (section 15) requires one.
- **Mitigation**: Implement the Google Drive upload, or another off-site target,
  before relying on backups. Until then, export the database by hand on a schedule
  and keep the copies off the host. Alert on any Failed row in the backup log.

### R-02: The web app has never been built, and the schema has never run

- **Evidence**: `README.md` ("Known limits") and `CLAUDE.md` say the web project
  has never been compiled and `database/schema.sql` has never been executed.
  The project file also writes the SchoolErp.Domain project reference GUID with
  doubled braces, which MSBuild may reject (inferred from `src/SchoolErp.Web/SchoolErp.Web.csproj`).
- **Impact**: The first Windows build and the first database run may fail. The
  stored procedures that guard identifiers and results are unverified.
- **Mitigation**: Do the first Windows build and a run against a SQL Server test
  database early. Fix the project reference. Add tests for the services and the
  two procedures.

### R-03: Results can be saved in two steps, not one

- **Evidence**: `SaveMarks` in `src/SchoolErp.Web/Services/ExamService.cs` calls
  `SaveChanges` once for the marks and again after recomputing results. The code
  comment says the write is "in the same transaction as the marks". No transaction
  scope is opened in that method. If the second save fails, the marks are saved
  but the results are stale.
- **Impact**: A tabulation can show results that do not match the marks.
- **Mitigation**: Wrap the marks write and the result writes in one `TransactionScope`,
  or recompute on read. Fix the comment to match.

### R-04: Automated tests cover only the domain library

- **Evidence**: The test project `src/SchoolErp.Domain.Tests` has 57 `[Fact]` and
  `[Theory]` declarations in two files. There are no tests for the web app, the
  services, the controllers, the schema or the browser demo. `README.md` reports
  99 tests in the domain project and two browser test suites (91 assertions and 168
  checks). The browser test files are not in the repository.
- **Impact**: Most of the system has no automated check. The counts in the README
  cannot be checked from the repository.
- **Mitigation**: Add service-level tests with an in-memory or test database. Add the
  browser test files, or remove the claims about them. Correct the test count in the README
  once it is checked.

## Medium

### R-05: Business rules exist in three places with no drift check

- **Evidence**: The rules are in C# (`src/SchoolErp.Domain`), in T-SQL
  (`usp_ComputeTermResult` in `database/schema.sql`) and in JavaScript
  (`docs/assets/js/core/domain.js`). No test compares them.
- **Impact**: A change in one place can leave the others wrong. The institution sees
  different results in the demo and in production.
- **Mitigation**: Write a shared set of test cases (inputs and expected outputs) that
  each runtime must pass. Run it in each runtime's test suite.

### R-06: Password hashes are not upgraded on sign-in

- **Evidence**: The comment on `HashPassword` in
  `src/SchoolErp.Web/Controllers/AccountController.cs` says old hashes are upgraded
  on the next sign-in. The sign-in code verifies the hash but never rewrites it.
- **Impact**: Passwords stay at the original iteration count (25,000 PBKDF2 SHA-1).
- **Mitigation**: Rewrite the hash after a successful sign-in when the iteration count
  is lower than the current value, or correct the comment. Consider a stronger hash
  function at the same time.

### R-07: A password change does not end existing sessions

- **Evidence**: The ChangePassword action in `src/SchoolErp.Web/Controllers/AccountController.cs` writes a new security stamp. No
  request code compares the stamp. The code comment in `src/SchoolErp.Web/Global.asax.cs`
  says the stamp is rotated when roles change. The rotation of the stamp is not checked
  anywhere.
- **Impact**: An old sign-in cookie stays valid after a password change, for up to 480 minutes.
- **Mitigation**: Store the stamp in the ticket at sign-in, and compare it with the user
  record in `Application_PostAuthenticateRequest`. This is a small change.

### R-08: Guardian verification is not implemented

- **Evidence**: `IsVerified` is set to false when a guardian is created
  (`src/SchoolErp.Web/Services/AdmissionService.cs`). No code sets it to true.
- **Impact**: The specification (section 10) requires a verification step before a
  guardian account is linked. Nothing enforces it.
- **Mitigation**: Add a verification step, or record in the requirements that it is
  deferred.

### R-09: The upload settings are unused

- **Evidence**: `Storage:UploadPath` and `Storage:MaxUploadBytes` are set in
  `src/SchoolErp.Web/Web.config`. No code reads them. No upload handler exists.
- **Impact**: Photos and admission documents (specification section 14) cannot be stored.
- **Mitigation**: Build the upload handler with the size limit and a path outside the web
  root, or remove the settings until it exists.

### R-10: SMS settings can cause failed messages

- **Evidence**: `SmsGatewayConfigured` is true when `Sms:Provider` is set. The SMS
  send method throws `NotSupportedException` because no provider is wired
  (`src/SchoolErp.Web/Services/SupportServices.cs`). The drain catches the error and
  retries up to five times, then marks the message Failed (inferred from the code read).
- **Impact**: Setting the provider key without the code leads to failed messages, not
  held ones.
- **Mitigation**: Leave the key empty until a provider is implemented, or make the
  SMS path refuse to run without a provider.

### R-11: Admission uses server local time

- **Evidence**: The Admit method in `src/SchoolErp.Web/Services/AdmissionService.cs` sets the admission date with DateTime.Now.Date
  (`src/SchoolErp.Web/Services/AdmissionService.cs`). Other timestamps use UTC.
- **Impact**: The identifier month depends on the server's time zone (inferred). A
  wrong time zone puts an admission in the wrong month's sequence.
- **Mitigation**: Use an explicit time zone for the institution (Bangladesh Standard Time
  is already used for the backup schedule) when computing the admission date.

## Low

### R-12: The free host limits the design

- **Evidence**: The specification (sections 3 and 17) notes 256 MB of RAM, no uptime
  guarantee and no custom domain. Sessions are kept in memory (`sessionState mode="InProc"`
  in `src/SchoolErp.Web/Web.config`), so a pool recycle signs everyone out.
- **Impact**: Slow pages or sign-outs on results day. Outages the institution cannot control.
- **Mitigation**: Move session state to SQL Server if sign-outs become a problem. Plan the
  upgrade path noted in the specification. Load-test the results pages before results day.

### R-13: Documentation contradicts the code in places

- **Evidence**:
  - The comment on `BaseController` in `src/SchoolErp.Web/Controllers/BaseController.cs`
    says "fourteen controllers". The code has ten.
  - The comment in `src/SchoolErp.Web/Services/BackupService.cs` points to a section "What is deliberately absent"
    in `ARCHITECTURE.md`. That section does not exist.
  - `README.md` says production uses ASP.NET Identity. The code uses its own user tables
    and forms authentication (`src/SchoolErp.Web/packages.config` has no Identity package).
  - The header of `database/schema.sql` says the file is generated from the same domain
    specification, and says a seed script holds the reference data. No seed script is in the repository.
- **Impact**: Reviewers may trust the wrong statement.
- **Mitigation**: Correct the comments and the README when touching these files.

### R-14: Two copies of the notes can drift

- **Evidence**: `obsidian-vault/` holds an older set of notes on the same system.
- **Impact**: The notes may describe behaviour that the code no longer has.
- **Mitigation**: Decide which set is the source of truth. Retire or update the other.

### R-15: The public demo shows no real login

- **Evidence**: `docs/assets/js/core/auth.js` lets a visitor pick any role. `README.md`
  says there are no credentials.
- **Impact**: None for the institution's data, which is not in the demo. Visitors may
  misread the role switcher as access control.
- **Mitigation**: Keep the notice on the demo page. Do not reuse demo code for real access
  control.

### R-16: The demo loads a web font from an external host

- **Evidence**: `docs/index.html` loads a font from Google Fonts.
- **Impact**: The demo makes a request to a third party when it opens. This is low risk.
- **Mitigation**: Host the font with the demo if the external request is not wanted.
