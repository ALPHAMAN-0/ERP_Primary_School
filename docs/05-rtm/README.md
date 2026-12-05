# Requirements Traceability Matrix

The requirements come from the specification, `school_college_erp_requirements.md` (cited as "spec section N"), and from `README.md`. A few come from code and configuration that state a rule. Their source column says `Inferred from code`. The matrix was traced against the repository at commit `5273628` on 2026-12-06. Requirements are never renumbered or reused. A requirement that no longer holds keeps its row with status `Removed`.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

Verification lists the test files that exercise the requirement. Status describes the code, not the tests. Tests were read, not run.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Admit a student and give them a permanent identifier in the form YYMMSSSS. The identifier is never reused, even after withdrawal (spec section 8) | `school_college_erp_requirements.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-database-first-ef6-with-sql-procedures.md) | `src/SchoolErp.Web/Services/AdmissionService.cs`, `src/SchoolErp.Domain/Identity/StudentIdentifier.cs`, `database/schema.sql` | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` (format and capacity only) | Implemented |
| FR-02 | Show the student list, search it and open a student profile (README "What's built") | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `src/SchoolErp.Web/Controllers/StudentsController.cs`, `src/SchoolErp.Web/Views/Students/Index.cshtml`, `src/SchoolErp.Web/Views/Students/Details.cshtml` | None (no automated test) | Implemented |
| FR-03 | One guardian account links to several children (spec section 10) | `school_college_erp_requirements.md` | [§5](../02-arc42/05-building-block-view.md) | `src/SchoolErp.Web/Services/AdmissionService.cs`, `src/SchoolErp.Web/Controllers/AccountController.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs` | None (no automated test) | Partial |
| FR-04 | A guardian is verified before the account is linked (spec section 10) | `school_college_erp_requirements.md` | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-08) | `src/SchoolErp.Web/Services/AdmissionService.cs` | None (no automated test) | Not implemented |
| FR-05 | Record a daily attendance register for classes KG to 10 (spec section 6) | `school_college_erp_requirements.md` | [§5](../02-arc42/05-building-block-view.md) | `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs`, `src/SchoolErp.Web/Views/Attendance/Register.cshtml` | None (no automated test) | Implemented |
| FR-06 | Record period-wise attendance for classes 11 and 12 (spec section 6) | `school_college_erp_requirements.md` | [§5](../02-arc42/05-building-block-view.md) | `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs` | None (no automated test) | Partial |
| FR-07 | Mark a student eligible when attendance is at least 70 percent, and show the shortfall (spec section 6, README "Verification") | `school_college_erp_requirements.md` | [§5](../02-arc42/05-building-block-view.md) | `src/SchoolErp.Domain/Attendance/AttendanceCalculator.cs`, `src/SchoolErp.Web/Views/Attendance/Eligibility.cshtml` | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` | Implemented |
| FR-08 | Convert marks to letter grades and grade points with the bands in spec section 7 | `school_college_erp_requirements.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-domain-rules-in-netstandard-library.md) | `src/SchoolErp.Domain/Grading/GradeScale.cs`, `src/SchoolErp.Domain/Grading/ResultCalculator.cs` | `src/SchoolErp.Domain.Tests/GradingTests.cs` | Implemented |
| FR-09 | A failing grade in any compulsory subject fails the whole result and publishes GPA 0.00 (spec section 7) | `school_college_erp_requirements.md` | [§10](../02-arc42/10-quality-requirements.md) (QS-01), [ADR-0003](../04-adr/0003-domain-rules-in-netstandard-library.md) | `src/SchoolErp.Domain/Grading/ResultCalculator.cs` | `src/SchoolErp.Domain.Tests/GradingTests.cs` | Implemented |
| FR-10 | The optional fourth subject is left out of the GPA divisor, adds only its grade points above 2.00, and cannot fail a student. GPA is truncated, not rounded (README "The rules that were worth getting exactly right") | `README.md` | [§10](../02-arc42/10-quality-requirements.md) (QS-02, QS-03) | `src/SchoolErp.Domain/Grading/ResultCalculator.cs`, `src/SchoolErp.Domain/Grading/GradeScale.cs` | `src/SchoolErp.Domain.Tests/GradingTests.cs` | Implemented |
| FR-11 | Enter marks for a subject for a whole class. Refuse marks outside the allowed range, and refuse changes to a locked term. Recompute the affected results | `README.md` | [§6](../02-arc42/06-runtime-view.md) (scenario 3) | `src/SchoolErp.Web/Services/ExamService.cs`, `src/SchoolErp.Web/Controllers/ExamsController.cs`, `src/SchoolErp.Web/Views/Exams/MarkEntry.cshtml` | None (no automated test) | Implemented |
| FR-12 | Rank a class by GPA and total marks, show a tabulation sheet, and let only an admin publish results | `school_college_erp_requirements.md` (section 7) and `README.md` | [§6](../02-arc42/06-runtime-view.md) | `src/SchoolErp.Web/Services/ExamService.cs`, `src/SchoolErp.Domain/Grading/ResultCalculator.cs`, `src/SchoolErp.Web/Controllers/ExamsController.cs` | `src/SchoolErp.Domain.Tests/GradingTests.cs` (ranking only) | Implemented |
| FR-13 | Print a report card that carries Bangla names and numerals (spec section 13) | `school_college_erp_requirements.md` | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Views/Exams/ReportCard.cshtml`, `src/SchoolErp.Domain/Common/BanglaFormatter.cs` | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` (formatter only) | Partial |
| FR-14 | Create fee invoices with waivers, and accrue a monthly late fine capped at 200 (spec section 11) | `school_college_erp_requirements.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-domain-rules-in-netstandard-library.md) | `src/SchoolErp.Domain/Fees/FeeCalculator.cs`, `src/SchoolErp.Web/Services/SupportServices.cs` | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` | Implemented |
| FR-15 | The accountant logs a cash payment and prints a receipt (spec section 11) | `school_college_erp_requirements.md` | [§5](../02-arc42/05-building-block-view.md) | `src/SchoolErp.Web/Controllers/RemainingControllers.cs`, `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/Views/Fees/Receipt.cshtml` | None (no automated test) | Implemented |
| FR-16 | Publish a notice and queue it for email (spec section 12) | `school_college_erp_requirements.md` | [§6](../02-arc42/06-runtime-view.md) | `src/SchoolErp.Web/Controllers/RemainingControllers.cs`, `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/Views/Notices/Create.cshtml` | None (no automated test) | Implemented |
| FR-17 | Send SMS notices to guardians (spec section 12, deferred by decision) | `school_college_erp_requirements.md` | [§2](../02-arc42/02-architecture-constraints.md) | `src/SchoolErp.Web/Services/SupportServices.cs` (the send method throws, because no provider is wired) | None (no automated test) | Not implemented |
| FR-18 | Switch each module on or off in Settings, and block the module's pages when it is off (spec section 4) | `school_college_erp_requirements.md` | [§4](../02-arc42/04-solution-strategy.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Filters/RequireModuleAttribute.cs`, `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`SettingsController`) | None (no automated test) | Implemented |
| FR-19 | Limit each screen to the fixed roles in spec section 9 | `school_college_erp_requirements.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-forms-authentication-with-roles-in-ticket.md) | `src/SchoolErp.Web/Controllers/StudentsController.cs`, `src/SchoolErp.Web/Controllers/ExamsController.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs`, `src/SchoolErp.Web/Global.asax.cs` | None (no automated test) | Implemented |
| FR-20 | Library, transport, hostel and HR and payroll modules, each off by default (spec sections 4 and 16) | `school_college_erp_requirements.md` | [§5](../02-arc42/05-building-block-view.md) | `docs/assets/js/modules/library.js`, `docs/assets/js/modules/transport.js`, `docs/assets/js/modules/hostel.js`, `docs/assets/js/modules/hr.js`, `docs/assets/js/core/facilities.js` | None (no automated test) | Partial |
| FR-21 | Run a nightly backup at 02:00 Bangladesh time, copy it off-site, and keep the last 30 days (spec section 15) | `school_college_erp_requirements.md` | [§7](../02-arc42/07-deployment-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-01) | `src/SchoolErp.Web/Services/BackupService.cs`, `src/SchoolErp.Web/App_Start/AppConfig.cs` | None (no automated test) | Partial |
| FR-22 | Store uploaded photos and documents on the filesystem, never in the database (spec section 14) | `school_college_erp_requirements.md` | [§2](../02-arc42/02-architecture-constraints.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-09) | `src/SchoolErp.Web/Web.config` (upload keys only; no code reads them) | None (no automated test) | Not implemented |
| FR-23 | Browser demo: generate a deterministic roster and attendance, keep visitor edits as an overlay, and let a visitor switch role with no login | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0006](../04-adr/0006-derived-data-with-write-overlay.md) | `docs/assets/js/core/data.js`, `docs/assets/js/core/store.js`, `docs/assets/js/core/auth.js`, `docs/assets/js/core/clock.js` | None (the browser test suites named in the README are not in the repository) | Implemented |
| FR-24 | Parent portal: a guardian sees each linked child's attendance percentage, dues and published results, and can switch between children (spec section 10) | `school_college_erp_requirements.md` | [§3](../02-arc42/03-context-and-scope.md), [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-20) | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`PortalController`), `src/SchoolErp.Web/Views/Portal/Index.cshtml`, `src/SchoolErp.Web/Views/Portal/NoChildrenLinked.cshtml` | None (no automated test) | Partial |
| FR-25 | Class routine (timetable) by class and teacher (spec section 16, Core) | `school_college_erp_requirements.md` | [§1](../02-arc42/01-introduction-and-goals.md), [§5](../02-arc42/05-building-block-view.md) | `database/schema.sql` (table `dbo.RoutineSlots`), `src/SchoolErp.Web/Data/Entities/Entities.cs`, `docs/assets/js/modules/routine.js` (browser demo) | None (no automated test) | Partial |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Sign-in protection: passwords hashed with PBKDF2 and a constant-time check. Five wrong passwords lock the account for 15 minutes. An unknown user and a wrong password get the same message | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-forms-authentication-with-roles-in-ticket.md) | `src/SchoolErp.Web/Controllers/AccountController.cs` | None (no automated test) | Implemented |
| NFR-02 | The sign-in cookie is HTTP only and secure when HTTPS is required. It lasts 480 minutes. Custom error pages hide stack traces | Inferred from code | [§7](../02-arc42/07-deployment-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/Controllers/AccountController.cs` | None (no automated test) | Implemented |
| NFR-03 | The app fits a host with 256 MB of RAM and one database (spec section 3) | `school_college_erp_requirements.md` | [§2](../02-arc42/02-architecture-constraints.md), [§10](../02-arc42/10-quality-requirements.md) (QS-11) | `src/SchoolErp.Web/Data/SchoolErpContext.cs` (lazy loading off), `src/SchoolErp.Web/Services/ExamService.cs`, `src/SchoolErp.Web/App_Start/AppConfig.cs` | None (no load test and no memory measurement) | Unverified |
| NFR-04 | Text is stored and sent as Unicode, so Bangla survives the round trip (spec section 13) | `school_college_erp_requirements.md` | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/Data/SchoolErpContext.cs`, `database/schema.sql` | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` (Bangla formatter tests) | Implemented |
| NFR-05 | Money is exact to two decimal places (spec section 11, `README.md`) | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Data/SchoolErpContext.cs` (decimal precision 12,2), `database/schema.sql` | None (no automated test) | Implemented |
| NFR-06 | The rules library has no web, database or storage dependency, so its tests run on any machine (`README.md`) | `README.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0003](../04-adr/0003-domain-rules-in-netstandard-library.md) | `src/SchoolErp.Domain/SchoolErp.Domain.csproj` | `src/SchoolErp.Domain.Tests/SchoolErp.Domain.Tests.csproj` | Implemented |
| NFR-07 | Audit trail: sign-in, sign-out, password change, admission, mark save and module switch are recorded with the acting user | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/SchoolErp.Web/Services/SupportServices.cs`, `database/schema.sql` (table `dbo.AuditLog`) | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 25 |
| Non-functional requirements (NFR) | 7 |
| Total requirements | 32 |
| Requirements with automated tests | 10 (FR 8, NFR 2) |
| Requirements without automated tests | 22 |
| FR `Implemented` / `Partial` / `Not implemented` | 15 / 7 / 3 |
| NFR `Implemented` / `Unverified` | 6 / 1 |

New IDs added in this update: FR-24 (parent portal) and FR-25 (class routine). Both were in the specification but missing from the earlier matrix.

## Gaps

### Requirements without automated tests

FR-02, FR-03, FR-04, FR-05, FR-06, FR-11, FR-15, FR-16, FR-17, FR-18, FR-19, FR-20, FR-21, FR-22, FR-23, FR-24, FR-25, NFR-01, NFR-02, NFR-03, NFR-05, NFR-07.

FR-01, FR-12 and FR-13 have tests, but each test covers only part of the requirement. The test files cover the domain library only.

### Partial requirements and why

- **FR-03.** Linking a child to a guardian exists. The verification step does not (FR-04).
- **FR-06.** Period mode is a per-grade setting (`dbo.Grades.AttendanceMode`), and any class can use it. Nothing in the code restricts classes 11 and 12 to periods. The seed data that sets the mode is not in the repository (`seed.sql` is referenced but absent).
- **FR-13.** The formatter is tested. Whether every Bangla figure on the card uses it was not checked.
- **FR-20.** Browser demo only. The web app has no controllers for these modules.
- **FR-21.** The local export and the retention code exist. The off-site upload always throws (R-01).
- **FR-24.** The portal finds children through the guardian account only. A Student account gets the "no children linked" page (R-20, inferred).
- **FR-25.** The `RoutineSlots` table and a browser demo screen exist. The web app has no routine controller or screen.

### Not implemented

- **FR-04.** The guardian verified flag is set to false on create and never set to true (R-08).
- **FR-17.** The SMS provider call is missing. SMS rows are held (R-10).
- **FR-22.** The upload configuration keys exist, and no code uses them (R-09).

### Unverified

- **NFR-03.** No load test or memory measurement exists in the repository.

### Documented features that the tests do not cover

- The schema and the admission and result procedures have never been run (R-02). FR-01's test covers the identifier format and capacity only.
- `README.md` reports 99 domain tests and two browser test suites (91 assertions and 168 checks). The repository has 57 `[Fact]` and `[Theory]` declarations in the domain tests, and the browser test files are not in the repository (R-04).
- `README.md` says production uses ASP.NET Identity. The code uses its own tables and forms authentication (R-13).
