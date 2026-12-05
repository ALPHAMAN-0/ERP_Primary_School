# Requirements traceability matrix

## 1. Sources and status legend

**Where the requirements came from.** The main source is the specification,
`school_college_erp_requirements.md`, cited as "spec section N". Some
requirements come from `README.md`. A few come from code and config that
state a rule, and their source says `Inferred from code`. Each row names its
source.

**Status legend**

| Status | Meaning |
|--------|---------|
| `Implemented` | The behaviour is in the code. It may still be untested in the repository. |
| `Partial` | Some of the behaviour is in the code. The rest is missing or only in the browser demo. |
| `Not implemented` | The requirement is described, but the code does not have it. |
| `Unverified` | Static reading cannot tell whether the requirement holds at runtime. |

**Verification** lists test files in the repository. A row with a test file is
counted as having automated tests, even when the test covers only part of the
requirement. Each such row says what the test covers.

## 2. Requirements

### Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Admit a student and give them a permanent identifier in the form YYMMSSSS. The identifier is never reused, even after withdrawal (spec section 8). | `school_college_erp_requirements.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-database-first-ef6-with-sql-procedures.md) | `src/SchoolErp.Web/Services/AdmissionService.cs`, `src/SchoolErp.Domain/Identity/StudentIdentifier.cs`, `database/schema.sql` | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` (format and capacity only; the allocation procedure has no test) | Implemented |
| FR-02 | Show the student list, search it and open a student profile (README "What's built"). | `README.md` | [§5](../architecture/05-building-block-view.md) | `src/SchoolErp.Web/Controllers/StudentsController.cs`, `src/SchoolErp.Web/Views/Students/Index.cshtml`, `src/SchoolErp.Web/Views/Students/Details.cshtml` | None (no automated test) | Implemented |
| FR-03 | One guardian account links to several children (spec section 10). | `school_college_erp_requirements.md` | [§5](../architecture/05-building-block-view.md) | `src/SchoolErp.Web/Services/AdmissionService.cs` (existing guardian), `src/SchoolErp.Web/Controllers/AccountController.cs` (sign-in by mobile), `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`PortalController`) | None (no automated test) | Partial: linking exists; the guardian verification step does not (see FR-04) |
| FR-04 | A guardian is verified before the account is linked (spec section 10). | `school_college_erp_requirements.md` | [§11](../architecture/11-risks-and-technical-debt.md) (R-08) | `src/SchoolErp.Web/Services/AdmissionService.cs` (sets the verified flag to false on create; nothing sets it to true) | None (no automated test) | Not implemented |
| FR-05 | Record a daily attendance register for classes KG to 10 (spec section 6). | `school_college_erp_requirements.md` | [§5](../architecture/05-building-block-view.md) | `src/SchoolErp.Web/Services/SupportServices.cs` (`AttendanceService`), `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`AttendanceController`), `src/SchoolErp.Web/Views/Attendance/Register.cshtml` | None (no automated test) | Implemented |
| FR-06 | Record period-wise attendance for classes 11 and 12 (spec section 6). | `school_college_erp_requirements.md` | [§5](../architecture/05-building-block-view.md) | `src/SchoolErp.Web/Services/SupportServices.cs` (`AttendanceService`), `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (the register takes a period for any class) | None (no automated test) | Partial: periods can be recorded for any class. The rule that classes 11 and 12 use periods is not enforced (inferred). |
| FR-07 | Mark a student eligible when attendance is at least 70 percent, and show the shortfall (spec section 6, README "Verification"). | `school_college_erp_requirements.md` | [§5](../architecture/05-building-block-view.md) | `src/SchoolErp.Domain/Attendance/AttendanceCalculator.cs`, `src/SchoolErp.Web/Views/Attendance/Eligibility.cshtml` | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` (attendance tests) | Implemented |
| FR-08 | Convert marks to letter grades and grade points with the bands in spec section 7. | `school_college_erp_requirements.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-domain-rules-in-netstandard-library.md) | `src/SchoolErp.Domain/Grading/GradeScale.cs`, `src/SchoolErp.Domain/Grading/ResultCalculator.cs` | `src/SchoolErp.Domain.Tests/GradingTests.cs` (every band boundary) | Implemented |
| FR-09 | A failing grade in any compulsory subject fails the whole result and publishes GPA 0.00 (spec section 7). | `school_college_erp_requirements.md` | [§10](../architecture/10-quality-requirements.md) (QS-01), [ADR-0003](../adr/0003-domain-rules-in-netstandard-library.md) | `src/SchoolErp.Domain/Grading/ResultCalculator.cs` | `src/SchoolErp.Domain.Tests/GradingTests.cs` | Implemented |
| FR-10 | The optional fourth subject is left out of the GPA divisor, adds only its grade points above 2.00, and cannot fail a student. GPA is truncated, not rounded (README "The rules that were worth getting exactly right"). | `README.md` | [§10](../architecture/10-quality-requirements.md) (QS-02, QS-03) | `src/SchoolErp.Domain/Grading/ResultCalculator.cs`, `src/SchoolErp.Domain/Grading/GradeScale.cs` | `src/SchoolErp.Domain.Tests/GradingTests.cs` | Implemented |
| FR-11 | Enter marks for a subject for a whole class. Refuse marks outside the allowed range, and refuse changes to a locked term. Recompute the affected results. | `README.md` | [§6](../architecture/06-runtime-view.md) (scenario 3) | `src/SchoolErp.Web/Services/ExamService.cs` (`SaveMarks`), `src/SchoolErp.Web/Controllers/ExamsController.cs` (`MarkEntry`), `src/SchoolErp.Web/Views/Exams/MarkEntry.cshtml` | None (no automated test) | Implemented |
| FR-12 | Rank a class by GPA and total marks, show a tabulation sheet, and let only an admin publish results. | `school_college_erp_requirements.md` (section 7) and `README.md` | [§6](../architecture/06-runtime-view.md) | `src/SchoolErp.Web/Services/ExamService.cs` (`Tabulate`), `src/SchoolErp.Domain/Grading/ResultCalculator.cs` (`ResultRanker`), `src/SchoolErp.Web/Controllers/ExamsController.cs` (`Publish`) | `src/SchoolErp.Domain.Tests/GradingTests.cs` (ranking tests only; publishing has no test) | Implemented |
| FR-13 | Print a report card that carries Bangla names and numerals (spec section 13). | `school_college_erp_requirements.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Views/Exams/ReportCard.cshtml`, `src/SchoolErp.Domain/Common/BanglaFormatter.cs` | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` (formatter tests only; the view has no test) | Partial: the formatter is tested. Whether every Bangla figure on the card uses it was not checked. |
| FR-14 | Create fee invoices with waivers, and accrue a monthly late fine capped at 200 (spec section 11). | `school_college_erp_requirements.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-domain-rules-in-netstandard-library.md) | `src/SchoolErp.Domain/Fees/FeeCalculator.cs`, `src/SchoolErp.Web/Services/SupportServices.cs` (`FeeService`) | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` (fee tests) | Implemented |
| FR-15 | The accountant logs a cash payment and prints a receipt (spec section 11). | `school_college_erp_requirements.md` | [§5](../architecture/05-building-block-view.md) | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`FeesController`), `src/SchoolErp.Web/Services/SupportServices.cs` (method Collect in FeeService), `src/SchoolErp.Web/Views/Fees/Receipt.cshtml` | None (no automated test) | Implemented |
| FR-16 | Publish a notice and queue it for email (spec section 12). | `school_college_erp_requirements.md` | [§6](../architecture/06-runtime-view.md) | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`NoticesController`), `src/SchoolErp.Web/Services/SupportServices.cs` (`NotificationService`), `src/SchoolErp.Web/Views/Notices/Create.cshtml` | None (no automated test) | Implemented |
| FR-17 | Send SMS notices to guardians (spec section 12, deferred by decision). | `school_college_erp_requirements.md` | [§2](../architecture/02-architecture-constraints.md) | `src/SchoolErp.Web/Services/SupportServices.cs` (`SendSms` throws because no provider is wired) | None (no automated test) | Not implemented |
| FR-18 | Switch each module on or off in Settings, and block the module's pages when it is off (spec section 4). | `school_college_erp_requirements.md` | [§4](../architecture/04-solution-strategy.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Filters/RequireModuleAttribute.cs`, `src/SchoolErp.Web/Services/SupportServices.cs` (`ModuleService`), `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`SettingsController`) | None (no automated test) | Implemented |
| FR-19 | Limit each screen to the fixed roles in spec section 9 (Admin, Teacher, Accountant, Librarian, Transport Manager, HR Manager, Student, Parent). | `school_college_erp_requirements.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-forms-authentication-with-roles-in-ticket.md) | `src/SchoolErp.Web/Controllers/StudentsController.cs`, `src/SchoolErp.Web/Controllers/ExamsController.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs`, `src/SchoolErp.Web/Global.asax.cs` | None (no automated test). The HR Manager role is not used in any web attribute. The Librarian role appears only in the student list. | Implemented |
| FR-20 | Library, transport, hostel and HR and payroll modules, each off by default (spec sections 4 and 16). | `school_college_erp_requirements.md` | [§5](../architecture/05-building-block-view.md) | `docs/assets/js/modules/library.js`, `docs/assets/js/modules/transport.js`, `docs/assets/js/modules/hostel.js`, `docs/assets/js/modules/hr.js`, `docs/assets/js/core/facilities.js` (browser demo only) | None (no automated test) | Partial: browser demo only. The web app has no controllers for these modules. |
| FR-21 | Run a nightly backup at 02:00 Bangladesh time, copy it off-site, and keep the last 30 days (spec section 15). | `school_college_erp_requirements.md` | [§7](../architecture/07-deployment-view.md), [§11](../architecture/11-risks-and-technical-debt.md) (R-01) | `src/SchoolErp.Web/Services/BackupService.cs`, `src/SchoolErp.Web/App_Start/AppConfig.cs` (schedule) | None (no automated test) | Partial: the local export and the retention code exist. The off-site upload always throws. |
| FR-22 | Store uploaded photos and documents on the filesystem, never in the database (spec section 14). | `school_college_erp_requirements.md` | [§2](../architecture/02-architecture-constraints.md), [§11](../architecture/11-risks-and-technical-debt.md) (R-09) | `src/SchoolErp.Web/Web.config` (upload keys only; no code reads them) | None (no automated test) | Not implemented |
| FR-23 | Browser demo: generate a deterministic roster and attendance, keep visitor edits as an overlay, and let a visitor switch role with no login. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0006](../adr/0006-derived-data-with-write-overlay.md) | `docs/assets/js/core/data.js`, `docs/assets/js/core/store.js`, `docs/assets/js/core/auth.js`, `docs/assets/js/core/clock.js` | None (the two browser test suites named in the README are not in the repository) | Implemented |

### Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Sign-in protection: passwords hashed with PBKDF2 and a constant-time check. Five wrong passwords lock the account for 15 minutes. The same message for an unknown user and a wrong password. | Inferred from code (`README.md` names the controller) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-forms-authentication-with-roles-in-ticket.md) | `src/SchoolErp.Web/Controllers/AccountController.cs` | None (no automated test). Hashes are not upgraded on sign-in (see [§11](../architecture/11-risks-and-technical-debt.md), R-06). | Implemented |
| NFR-02 | The sign-in cookie is HTTP only and secure when HTTPS is required. It lasts 480 minutes. Custom error pages hide stack traces. | Inferred from code | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/Controllers/AccountController.cs` | None (no automated test) | Implemented |
| NFR-03 | The app fits a host with 256 MB of RAM and one database (spec section 3). | `school_college_erp_requirements.md` | [§2](../architecture/02-architecture-constraints.md), [§10](../architecture/10-quality-requirements.md) (QS-11) | `src/SchoolErp.Web/Data/SchoolErpContext.cs` (lazy loading off), `src/SchoolErp.Web/Services/ExamService.cs` (one query per class), `src/SchoolErp.Web/App_Start/AppConfig.cs` (Hangfire polls once a minute) | None (no load test and no memory measurement in the repository) | Unverified |
| NFR-04 | Text is stored and sent as Unicode, so Bangla survives the round trip (spec section 13). | `school_college_erp_requirements.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Web.config` (UTF-8 throughout), `src/SchoolErp.Web/Data/SchoolErpContext.cs` (Unicode strings), `database/schema.sql` (`NVARCHAR` columns) | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` (Bangla formatter tests) | Implemented |
| NFR-05 | Money is exact to two decimal places (spec section 11, `README.md`). | `README.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Data/SchoolErpContext.cs` (decimal precision 12,2), `database/schema.sql` | None (no automated test) | Implemented |
| NFR-06 | The rules library has no web, database or storage dependency, so its tests run on any machine (`README.md`). | `README.md` | [§2](../architecture/02-architecture-constraints.md), [ADR-0003](../adr/0003-domain-rules-in-netstandard-library.md) | `src/SchoolErp.Domain/SchoolErp.Domain.csproj` | `src/SchoolErp.Domain.Tests/SchoolErp.Domain.Tests.csproj` | Implemented |
| NFR-07 | Audit trail: sign-in, sign-out, password change, admission, mark save and module switch are recorded with the acting user. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Services/SupportServices.cs` (`AuditService`), `database/schema.sql` (audit table) | None (no automated test) | Implemented |

## 3. Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 23 |
| Non-functional requirements (NFR) | 7 |
| Total requirements | 30 |
| Requirements with automated tests (FR 8, NFR 2) | 10 |
| Requirements without automated tests | 20 |
| FR `Implemented` | 15 |
| FR `Partial` | 5 (FR-03, FR-06, FR-13, FR-20, FR-21) |
| FR `Not implemented` | 3 (FR-04, FR-17, FR-22) |
| NFR `Unverified` | 1 (NFR-03) |

The automated tests all sit in `src/SchoolErp.Domain.Tests/`. They cover the
domain rules. No test covers the web app, the services, the stored procedures,
or the browser demo.

## 4. Gaps

### Requirements without automated tests

- FR-02, FR-03, FR-04, FR-05, FR-06, FR-11, FR-15, FR-16, FR-17, FR-18, FR-19, FR-20, FR-21, FR-22, FR-23
- NFR-01, NFR-02, NFR-03, NFR-05, NFR-07

FR-01, FR-12 and FR-13 have tests, but each test covers only part of the requirement.

### Documented features missing from the code

- **Guardian verification** (FR-04). The field exists and is never set to true.
- **SMS notices** (FR-17). The queue exists. The provider call is missing.
- **Off-site backup upload** (FR-21). The upload always throws.
- **Photo and document uploads** (FR-22). The configuration keys exist, and no code uses them.
- **Library, transport, hostel, and HR and payroll in the web app** (FR-20). Only the browser demo has them.
- **Class routine** (specification section 16, Core). The browser demo has a routine screen. The web app has no routine controller.
- **HR Manager and Librarian roles** (FR-19). No web attribute uses the HR Manager role. The Librarian role appears only in the student list's role list.

### Tests named in the documentation but not in the repository

- `README.md` reports 99 domain tests. The repository has 57 `[Fact]` and `[Theory]`
  declarations in two files. Theory cases can add more tests, so the count was not checked.
- `README.md` describes two browser test suites (91 assertions and 168 checks). Their files are not in the repository.
