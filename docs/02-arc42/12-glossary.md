# 12. Glossary

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. One numbered file per significant decision, in [docs/04-adr](../04-adr/README.md) |
| arc42 | The 12-section template for architecture documentation used in this folder |
| Attendance mode | Setting on each grade: `Daily` for a register per day, or `Period` for a register per period (`dbo.Grades`) |
| Board eligibility | The rule that a student needs at least 70 percent attendance to be eligible (specification section 6) |
| C4 model | The four-level diagram model (context, container, component, code), with a deployment view, in [docs/03-c4-model](../03-c4-model/README.md) |
| Class section | A class within a grade (`dbo.ClassSections`) |
| Composition root | The place where services are created and wired together. Here, the `ServiceLocator` class |
| Compulsory subject | A subject whose failure fails the whole term result |
| Domain library | The `SchoolErp.Domain` project with the grading, identifier, attendance and fee rules |
| Enrolment | A student's place in a class section for an academic year (`dbo.Enrolments`) |
| EIIN | Educational Institution Identification Number, shown on report cards from configuration |
| Fine | The late fee for an overdue balance: 20 per overdue month, capped at 200 |
| GPA | Grade point average. Mean of the compulsory subject grade points, with the optional subject's excess above 2.00 added, truncated to two places, and capped at 5.00 |
| GPA-5 | A result with GPA 5.00, the maximum grade point |
| Group | An academic group. The schema uses the codes SCI, BUS and HUM (`dbo.Groups`) |
| Guardian | The parent or guardian account linked to one or more students (`dbo.Guardians`) |
| Hangfire | The background job library used for the nightly backup and the notification drain |
| Held | A notification status. The message waits because no SMS gateway is configured |
| Identifier | The permanent student number in the form `YYMMSSSS`: two digits for the admission year, two for the month, four for the serial. Never reused |
| localStorage | Browser storage used by the demo to keep visitor edits |
| MADR | Markdown Architectural Decision Records, the format used for the ADRs |
| Module switch | A setting that turns a module on or off. A switched-off module's pages redirect to a notice |
| Overlay | The visitor's edits in the demo, stored as a delta over the generated data |
| Persona | A demo user picked with the role switcher. Each persona has one of the eight roles |
| RTM | Requirements traceability matrix, in [docs/05-rtm](../05-rtm/README.md) |
| Result | The stored outcome of an exam term for one student: GPA, letter, total marks and failed subjects (`dbo.TermResults`) |
| Role | One of eight fixed roles: Admin, Teacher, Accountant, Librarian, Transport Manager, HR Manager, Student and Parent (specification section 9) |
| Roll number | The student's number within a class section (`dbo.Enrolments`) |
| Time Machine | The demo's date override, which simulates another date |
| Waiver | A percentage discount on a fee invoice (`dbo.Waivers`). A full waiver is 100 percent |

**Evidence:** `src/SchoolErp.Domain/`, `src/SchoolErp.Web/Data/Entities/Entities.cs`, `database/schema.sql`, `school_college_erp_requirements.md`, `docs/assets/js/core/clock.js`
