# 6. Runtime view

Three important scenarios of the production web app are shown below, followed by two background behaviours. Each diagram follows the code path in the named files. The participant names follow [C4 Level 3](../03-c4-model/03-component.md).

## Scenario 1: sign-in with lockout

A guardian can sign in with the mobile number recorded at admission. Staff sign in with a user name. An unknown user and a wrong password get the same message, so an attacker cannot learn which accounts exist from a wrong password. A locked account gets its own message with the unlock time. That message is shown only for accounts that exist, so it does reveal which accounts exist once they are locked (see [risks](11-risks-and-technical-debt.md), R-17).

Source: `src/SchoolErp.Web/Controllers/AccountController.cs`. The role rebuild on each request is in `src/SchoolErp.Web/Global.asax.cs`, method `Application_PostAuthenticateRequest`.

```mermaid
sequenceDiagram
    participant S as Staff or Parent browser
    participant A as Account Controller
    participant D as Data Context
    participant G as Request Filters
    participant M as Module and Audit Services
    S->>A: POST sign-in with user name or mobile, and password
    A->>D: find user by user name or mobile
    alt user not found
        A-->>S: generic failure message
    else user found and locked
        A-->>S: locked message with unlock time
    else user found
        A->>A: verify PBKDF2 hash with constant-time compare
        alt wrong password or inactive
            A->>D: count failure, lock for 15 minutes after 5 failures
            A-->>S: generic failure message
        else correct password
            A->>D: reset failure count, record last login
            A->>D: read role codes for the user
            A-->>S: forms cookie with roles in the ticket
            A->>M: write audit entry auth.login
            A-->>S: redirect to change password or home
        end
    end
    S->>G: next request
    G->>G: rebuild principal from ticket roles
```

## Scenario 2: admitting a student

The admission allocates a permanent identifier and inserts the student, the guardian (if new) and the enrolment in one serializable transaction. If any insert fails, the identifier counter rolls back with it.

Source: `src/SchoolErp.Web/Services/AdmissionService.cs`, `src/SchoolErp.Web/Controllers/RemainingControllers.cs` (`AdmissionsController`), `database/schema.sql` (procedure `usp_AllocateStudentId`).

```mermaid
sequenceDiagram
    participant C as Student Controllers
    participant S as Admission Service
    participant D as Data Context
    participant P as School Database
    participant U as Module and Audit Services
    C->>S: Admit with request and acting user
    S->>D: load class section and current academic year
    S->>S: open serializable transaction scope
    S->>P: EXEC usp_AllocateStudentId with admission date
    P-->>S: new 8 character identifier
    S->>S: check identifier format
    S->>D: add guardian if not an existing guardian
    S->>D: add student and enrolment with next roll number
    S->>D: save changes
    S->>U: record admission.create
    S->>S: complete transaction
    S-->>C: created student
```

Points to note:

- The admission date is the server's local date (`DateTime.Now.Date` in `AdmissionService.Admit`). The identifier month therefore depends on the server time zone (see [risks](11-risks-and-technical-debt.md), R-11).
- A new guardian is created with `IsVerified` set to false. Nothing sets it to true (FR-04).

## Scenario 3: saving marks and recomputing the result

Saving marks for one subject can change the whole result of a candidate, because one failed compulsory subject makes the GPA 0.00. The service therefore recomputes every candidate in the payload.

Source: `src/SchoolErp.Web/Services/ExamService.cs` (method `SaveMarks`, `RecomputeStoredResult`), `src/SchoolErp.Web/Controllers/ExamsController.cs` (method `MarkEntry`), `src/SchoolErp.Domain/Grading/ResultCalculator.cs`.

```mermaid
sequenceDiagram
    participant C as Exams Controller
    participant E as Exam Service
    participant D as Data Context
    participant R as Domain Library
    C->>E: SaveMarks for term, subject and marks by student
    E->>D: load exam term
    alt term is locked
        E-->>C: refuse with message
    else term open
        E->>D: load existing marks for the subject
        E->>E: check each mark is within 0 to full marks
        E->>D: add or update changed marks
        E->>D: save changes (first write)
        loop each student in the payload
            E->>D: load all marks for the student in the term
            E->>R: compute GPA, letter and failed subjects
            R-->>E: term result
            E->>D: add or update stored term result
        end
        E->>D: save changes (second write, no transaction scope)
        E->>E: record marks.save in audit log
        E-->>C: count of changed marks
    end
```

The two `SaveChanges` calls are not in one transaction. If the second fails, the marks are saved and the stored results are stale (see [risks](11-risks-and-technical-debt.md), R-03).

## Background behaviour: nightly backup

At 02:00 Bangladesh time, Hangfire runs `BackupService`. It executes `BACKUP DATABASE` with compression to a staging folder, then calls the off-site upload. The upload always throws, so the backup log records the run as Failed. The local files are deleted in the `finally` block, and backup files older than the retention period are removed. Source: `src/SchoolErp.Web/Services/BackupService.cs`, `src/SchoolErp.Web/App_Start/AppConfig.cs`.

## Background behaviour: notification drain

Every 15 minutes, Hangfire drains the outbound queue in batches of 100. Email is sent through `SmtpClient`. An SMS row is set to Held when no provider is configured. An SMS row that fails is retried up to five times, then marked Failed. Source: `src/SchoolErp.Web/Services/SupportServices.cs`, `src/SchoolErp.Web/App_Start/AppConfig.cs`.

## Browser demo

In the demo, each screen reads the current date from `docs/assets/js/core/clock.js` and reads or writes visitor edits through `docs/assets/js/core/store.js`. Reset deletes the overlay key. Source: `docs/assets/js/core/clock.js`, `docs/assets/js/core/store.js`.

**Evidence:** `src/SchoolErp.Web/Controllers/AccountController.cs`, `src/SchoolErp.Web/Services/AdmissionService.cs`, `src/SchoolErp.Web/Services/ExamService.cs`, `src/SchoolErp.Web/Services/BackupService.cs`, `src/SchoolErp.Web/Services/SupportServices.cs`, `database/schema.sql`
