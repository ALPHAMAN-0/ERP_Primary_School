# 1. Introduction and goals

The system is a school and college management system for one institution. The institution runs a school section (KG to Class 10) and a college section (Class 11 to 12) under one administration. The specification (`school_college_erp_requirements.md`) says the system is for day-to-day use, not a demo, and it covers about 3,000 students.

The repository contains two things:

- The production application: ASP.NET MVC 5 on .NET Framework 4.8, Entity Framework 6, SQL Server and Hangfire for background jobs (`src/SchoolErp.Web/`).
- A browser demo of the same system, served as static files from `docs/`. The demo works with no server and no login.

## Requirements overview

The specification lists the modules below. Each one has an on or off switch in Settings (specification section 4). The full list of requirements, with IDs and status, is in the [traceability matrix](../05-rtm/README.md).

| Module | Default at launch | What the code does |
|--------|-------------------|--------------------|
| Admissions | on | Admits a student and allocates a permanent identifier in the form YYMMSSSS |
| Student profiles | on | Lists, searches and shows student records |
| Attendance | on | Records a daily register or period register, and checks eligibility against a 70 percent threshold |
| Exams and results | on | Mark entry, class tabulation, GPA, publishing and report cards |
| Class routine | on | Timetable by class and teacher. Browser demo only; the web app has no routine screen |
| Fees and accounts | on | Invoices, waivers, cash collection, receipts and dues |
| Notice board | on | Publishes notices and queues email |
| Parent portal | on | One guardian account for several children |
| Library, transport, hostel, HR and payroll | off | Browser demo only. The production code has no controllers for these modules |

Source: `README.md` (module table), `school_college_erp_requirements.md` (section 4), `src/SchoolErp.Web/Controllers/`.

## Quality goals

The five goals below are in priority order. The specification does not rank them, so the order is inferred from the specification and the code comments.

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Correctness of results and fees (ISO 25010: functional correctness) | Grades, GPA, eligibility and money must match the board rules exactly. The motivation is inferred from the comments in the grading and fee code. Related: NFR-05, see [RTM](../05-rtm/README.md#non-functional-requirements) |
| 2 | Permanent, unique student identifiers (ISO 25010: reliability) | An identifier is never reused. The database enforces this as the primary key (`database/schema.sql`) |
| 3 | Security of student and guardian data (ISO 25010: security) | Role-based access, sign-in lockout and no stack traces shown to users. Related: NFR-01, NFR-02, see [RTM](../05-rtm/README.md#non-functional-requirements) |
| 4 | Runs on a small host (ISO 25010: performance efficiency) | The target is 256 MB of RAM and one database (specification section 3). Related: NFR-03 |
| 5 | Bangla text (ISO 25010: compatibility) | Report cards and receipts carry Bangla names and numerals. Related: NFR-04 |

## Stakeholders

| Role | Interest | Source |
|------|----------|--------|
| Admin | Configures modules, admits students, publishes results | Specification section 9 and the `Authorize` attributes in the controllers |
| Teacher | Takes attendance, enters marks, posts notices | `src/SchoolErp.Web/Controllers/ExamsController.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs` |
| Accountant | Collects fees and checks dues | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` |
| Librarian, Transport Manager, HR Manager | Owners of the modules that are off by default | Specification section 9. Only the Librarian and Transport roles appear in a web attribute |
| Parent and Student | Read results, attendance and dues | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`PortalController`) |
| Institution (owner) | Decides on paid services such as SMS | Specification section 12 and `src/SchoolErp.Web/Web.config` comments |
| Maintainers | Keep the two runtimes in step | `CLAUDE.md`, `ARCHITECTURE.md` |

Individuals are not named here; the repository names none.

**Evidence:** `README.md`, `school_college_erp_requirements.md`, `src/SchoolErp.Web/Controllers/`, `src/SchoolErp.Web/Web.config`, `CLAUDE.md`
