# 1. Introduction and goals

## Purpose

The system is a school and college management system for one composite
institution. The institution runs a school section (KG to Class 10) and a
college section (Class 11 to 12) under one administration. The specification
(`school_college_erp_requirements.md`) says the system is for real day-to-day
use, not a demo. It covers about 3,000 students.

The repository contains two things:

- The production application: ASP.NET MVC 5 on .NET Framework 4.8, Entity
  Framework 6, SQL Server, Hangfire for background jobs (`src/SchoolErp.Web/`).
- A browser demo of the same system, served as static files from `docs/`.
  The demo works with no server and no login.

## Key features

The specification lists these modules. Each one has an on or off switch in
Settings.

| Module | Default at launch | What the code does |
|--------|-------------------|--------------------|
| Admissions | on | Admits a student and allocates a permanent identifier in the form YYMMSSSS |
| Student profiles | on | Lists, searches and shows student records |
| Attendance | on | Records a daily register and calculates eligibility against a 70 percent threshold |
| Exams and results | on | Mark entry, class tabulation, GPA, report cards |
| Class routine | on | Timetable by class and teacher (browser demo) |
| Fees and accounts | on | Invoices, waivers, cash collection, receipts, dues |
| Notice board | on | Publishes notices and queues email |
| Parent portal | on | One guardian account for several children |
| Library, transport, hostel, HR and payroll | off | Browser demo only. No web controllers exist for these in the production code |

Source: `README.md` (module table), `school_college_erp_requirements.md`
section 4, `src/SchoolErp.Web/Controllers/`.

## Quality goals

The top five quality goals, in order of weight, are inferred from the
specification and the code comments. The specification does not rank them.

1. **Correct results and fees.** Grades, GPA, eligibility and money must match
   the board rules exactly. A fee ledger must not drift (inferred). See
   [quality requirements](10-quality-requirements.md).
2. **Permanent, unique student identifiers.** An identifier is never reused.
3. **Security of student and guardian data.** Role-based access, login lockout,
   and no stack traces shown to users.
4. **Runs on a small host.** The target is 256 MB of RAM and one database.
5. **Bangla text.** Student documents such as report cards carry Bangla names
   and numerals.

## Stakeholders

| Role | Interest | Source |
|------|----------|--------|
| Admin | Configures modules, admits students, publishes results | `Roles` in the specification section 9 and `Authorize` attributes in the controllers |
| Teacher | Takes attendance, enters marks, posts notices | `src/SchoolErp.Web/Controllers/` |
| Accountant | Collects fees and checks dues | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` |
| Librarian, transport manager, HR manager | Module owners for off-by-default modules | Specification section 9 (browser demo only in code) |
| Parent and student | Views results, attendance and dues | `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`PortalController`) |
| Institution (owner) | Decides on paid services such as SMS | Specification section 12, `src/SchoolErp.Web/Web.config` comments |
| Maintainers | Keep the two runtimes in step | `CLAUDE.md`, `ARCHITECTURE.md` |

Named individuals are not listed. The repository does not name them.
