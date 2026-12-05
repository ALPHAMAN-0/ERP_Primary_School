# 12. Glossary

Terms are listed in alphabetical order within each group. Where a term comes
from the specification, the section number is given.

## Education terms

| Term | Meaning | Source |
|------|---------|--------|
| Class 11 and 12 | The college section (HSC), with period-wise attendance | Specification section 5 |
| EIIN | The education institution identification number, printed on report cards | `src/SchoolErp.Web/Web.config` (`Institution:Eiin`), `src/SchoolErp.Web/Views/Exams/ReportCard.cshtml` |
| Fourth subject (optional subject) | A subject outside the GPA divisor. Grade points above 2.00 add a bonus. A fail in it does not fail the student. | `src/SchoolErp.Domain/Grading/ResultCalculator.cs` |
| GPA | Grade point average on a 0 to 5 scale. Truncated, not rounded. | Specification section 7 |
| Grade band | The mark range that maps to a letter grade and grade point | `src/SchoolErp.Domain/Grading/GradeScale.cs` |
| HSC | Higher Secondary School Certificate, the exam at the end of Class 12 | Specification section 5 |
| KG | Kindergarten, the start of the school section | Specification section 5 |
| Period-wise attendance | Attendance recorded for each subject period, used in the college section | Specification section 6 |
| SSC | Secondary School Certificate, the exam at the end of Class 10 | Specification section 5 |
| Tabulation | The class result sheet, ranked by GPA and then by total marks | `src/SchoolErp.Web/Services/ExamService.cs` (method `Tabulate`) |
| Term | An exam term, as stored in the `ExamTerms` entity. It has a published flag and a locked flag. Marks cannot be saved once it is locked. | `src/SchoolErp.Web/Data/Entities/Entities.cs`, `src/SchoolErp.Web/Services/ExamService.cs` |
| 70 percent threshold | The minimum attendance for board eligibility. A hard flag, not a statistic. | `src/SchoolErp.Domain/Attendance/AttendanceCalculator.cs` |

## Business terms

| Term | Meaning | Source |
|------|---------|--------|
| Enrolment | A student's place in a class section for an academic year, with a roll number | `src/SchoolErp.Web/Services/AdmissionService.cs` |
| Fail rule | A fail in any compulsory subject fails the whole result and publishes GPA 0.00 | Specification section 7 |
| Guardian | The parent or guardian account. One guardian can have several children. | Specification section 10 |
| Late fine | A monthly charge on overdue invoices, capped at 200 | `src/SchoolErp.Domain/Fees/FeeCalculator.cs` |
| Invoice | A bill for fees for a student. Its status follows what has been received. | `src/SchoolErp.Domain/Fees/FeeCalculator.cs` |
| Ledger | The record of invoices, payments and balances for a student | `src/SchoolErp.Web/Services/SupportServices.cs` (`FeeService`) |
| Module switch | An on or off setting for one module, enforced on each controller | `src/SchoolErp.Web/Filters/RequireModuleAttribute.cs` |
| Student identifier | The permanent eight-digit ID in the form YYMMSSSS. Never reused. | `src/SchoolErp.Domain/Identity/StudentIdentifier.cs` |
| Waiver | A fee discount, given as a percentage. The codes include a "none" waiver. | `src/SchoolErp.Domain/Fees/FeeCalculator.cs` |

## Technical terms

| Term | Meaning | Source |
|------|---------|--------|
| arc42 | A template for architecture documentation with twelve sections | https://arc42.org |
| ADR | Architecture Decision Record. A short file that records one decision. | `docs/adr/` |
| Browser demo (browser twin) | The static, server-free version of the system in `docs/` | `README.md` |
| EF6 | Entity Framework 6, the data access library used by the web app | `src/SchoolErp.Web/Data/SchoolErpContext.cs` |
| Forms authentication | ASP.NET cookie-based sign-in | `src/SchoolErp.Web/Web.config` |
| Hangfire | A library for background jobs. Runs the nightly backup and the notification queue. | `src/SchoolErp.Web/App_Start/AppConfig.cs` |
| Jekyll | The static site builder that GitHub Pages runs on `docs/` | Repository layout (inferred) |
| Mermaid | A text format for diagrams. Used in these docs. | `docs/architecture/` |
| Overlay | The visitor's edits in the demo, stored on top of the computed baseline | `docs/assets/js/core/store.js` |
| PBKDF2 | The password hashing function used for stored passwords | `src/SchoolErp.Web/Controllers/AccountController.cs` |
| RTM | Requirements traceability matrix. Links each requirement to design, code and tests. | `docs/requirements/traceability-matrix.md` |
| Stored procedure | A SQL Server routine, here used for identifier allocation and result computation | `database/schema.sql` |
| Time Machine | The demo's single clock function, which lets any date be simulated | `docs/assets/js/core/clock.js` |
| UPDLOCK and HOLDLOCK | SQL lock hints that stop two admissions taking the same serial | `database/schema.sql` (`usp_AllocateStudentId`) |
| xUnit | The test framework for the domain library | `src/SchoolErp.Domain.Tests/SchoolErp.Domain.Tests.csproj` |
