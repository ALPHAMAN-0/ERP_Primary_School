# 6. Runtime view

Three important scenarios of the production web app are shown below. Each
diagram follows the code path in the named files.

## Scenario 1: sign-in with lockout

A guardian can sign in with the mobile number recorded at admission. Staff sign
in with a user name. An unknown user and a wrong password get the same message,
so an attacker cannot tell which numbers are registered. A locked account gets
its own message that gives the unlock time.

Source: `src/SchoolErp.Web/Controllers/AccountController.cs`. The role rebuild
on each request is in `src/SchoolErp.Web/Global.asax.cs`, method
`Application_PostAuthenticateRequest`.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as AccountController
    participant D as SchoolErpContext
    participant G as Global.asax.cs
    B->>A: POST Login with user name or mobile and password
    A->>D: find user by user name or mobile
    alt user not found
        A-->>B: generic failure message
    else user found and locked
        A-->>B: locked message with unlock time
    else user found
        A->>A: verify PBKDF2 hash with constant time compare
        alt wrong password or inactive
            A->>D: count failure, lock for 15 minutes after 5 failures
            A-->>B: generic failure message
        else correct password
            A->>D: reset failure count, record last login
            A->>D: read role codes for the user
            A-->>B: forms cookie with roles in the ticket
            A->>D: write audit entry auth.login
            A-->>B: redirect to change password or home
        end
    end
    B->>G: next request
    G->>G: rebuild principal from ticket roles
```

## Scenario 2: admitting a student

The admission allocates a permanent identifier and inserts the student, the
guardian (if new) and the enrolment in one serializable transaction. If the
insert fails, the identifier counter rolls back with it.

Source: `src/SchoolErp.Web/Services/AdmissionService.cs`,
`src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`AdmissionsController`),
`database/schema.sql` (procedure `usp_AllocateStudentId`).

```mermaid
sequenceDiagram
    participant C as AdmissionsController
    participant S as AdmissionService
    participant D as SchoolErpContext
    participant P as usp_AllocateStudentId
    participant U as AuditService
    C->>S: Admit with request and acting user
    S->>D: load class section and current academic year
    S->>S: open serializable TransactionScope
    S->>P: EXEC with admission date
    P-->>S: new 8 character identifier
    S->>S: check identifier format
    S->>D: add guardian if not an existing guardian
    S->>D: add student and enrolment with next roll number
    S->>D: SaveChanges
    S->>U: record admission.create
    S->>S: complete transaction
    S-->>C: created student
```

## Scenario 3: saving marks and recomputing the result

Saving marks for one subject can change the whole result of a candidate. The
fail rule means one entry can change the GPA to 0.00. So the service recomputes
every affected candidate. The grading rules come from the domain library.

Source: `src/SchoolErp.Web/Services/ExamService.cs` (method `SaveMarks`,
`RecomputeStoredResult`), `src/SchoolErp.Web/Controllers/ExamsController.cs`
(method `MarkEntry`), `src/SchoolErp.Domain/Grading/ResultCalculator.cs`.

```mermaid
sequenceDiagram
    participant C as ExamsController
    participant E as ExamService
    participant D as SchoolErpContext
    participant R as ResultCalculator
    C->>E: SaveMarks for term, subject and marks by student
    E->>D: load exam term
    alt term is locked
        E-->>C: refuse with message
    else term open
        E->>D: load existing marks for the subject
        E->>E: check each mark is within 0 to full marks
        E->>D: add or update changed marks
        E->>D: SaveChanges
        loop each student in the payload
            E->>D: load all marks for the student in the term
            E->>R: Compute GPA, letter and failed subjects
            R-->>E: TermResult
            E->>D: add or update stored term result
        end
        E->>D: SaveChanges
        E->>E: record marks.save in audit log
        E-->>C: count of changed marks
    end
```

## Other runtime behaviour

- Nightly backup at 02:00 Bangladesh time runs the `BACKUP DATABASE` command,
  compresses the file, and tries an off-site upload. The upload step throws
  today, so the run is recorded as failed (see [risks](11-risks-and-technical-debt.md)).
  Source: `src/SchoolErp.Web/Services/BackupService.cs`.
- A notification drain runs every 15 minutes. It sends queued email. SMS rows
  are set to Held when no gateway is configured. Source:
  `src/SchoolErp.Web/Services/SupportServices.cs`.
- In the browser demo, each screen reads the current date from `docs/assets/js/core/clock.js`
  and reads or writes visitor edits through `docs/assets/js/core/store.js`. Source:
  `docs/assets/js/core/clock.js`, `docs/assets/js/core/store.js`.
