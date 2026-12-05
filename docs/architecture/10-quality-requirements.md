# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality of the ERP"] --> C["Correctness"]
    Q --> S["Security"]
    Q --> P["Performance on a small host"]
    Q --> L["Language and documents"]
    Q --> M["Maintainability"]
    C --> C1["Grades follow the board rules"]
    C --> C2["Identifiers are unique and never reused"]
    C --> C3["Fee ledger uses exact money"]
    S --> S1["Only allowed roles reach a screen"]
    S --> S2["Brute force on sign-in is limited"]
    S --> S3["Errors do not show stack traces"]
    P --> P1["Fits 256 MB of RAM"]
    P --> P2["Results day stays usable"]
    L --> L1["Bangla text survives the round trip"]
    M --> M1["Rules are tested in one place"]
    M --> M2["Demo and production stay in step"]
```

The tree lists the goals from the specification and the code. Only the leaves
marked in the scenarios below have a stated measure. Other leaves are goals
without a measure in the repository.

## Quality scenarios

| ID | Quality | Stimulus | Expected response | Verification |
|----|---------|----------|-------------------|--------------|
| QS-01 | Correctness | A candidate has one compulsory subject at 32 out of 100 | The result is F and the GPA is 0.00, whatever the other subjects | `src/SchoolErp.Domain.Tests/GradingTests.cs` |
| QS-02 | Correctness | A candidate has a 4th (optional) subject at 5.00 | The bonus above 2.00 is added, the divisor excludes that subject, and the GPA never exceeds 5.00 | `src/SchoolErp.Domain.Tests/GradingTests.cs` |
| QS-03 | Correctness | A GPA is 4.999 | The published GPA is 4.99 (truncated, not rounded) | `src/SchoolErp.Domain.Tests/GradingTests.cs` |
| QS-04 | Correctness | Attendance is 70 percent on the threshold | The candidate is eligible. Below 70 is not. | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` |
| QS-05 | Correctness | Two admissions happen in the same second | Each receives a different identifier. The identifier is never reused. | None (the procedure has not been run, see [risks](11-risks-and-technical-debt.md)) |
| QS-06 | Correctness | A fee waiver is 100 percent | Nothing is payable. Gross equals discount. | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` |
| QS-07 | Security | Five wrong passwords for one account | The account is locked for 15 minutes | None (no automated test) |
| QS-08 | Security | A user opens a page for a role they do not have | The request is refused by the authorisation filter | None (no automated test) |
| QS-09 | Security | A module is switched off and its URL is opened | The user is sent to the "module disabled" page | None (no automated test) |
| QS-10 | Security | An unhandled error happens for a parent | The parent sees a generic error page, and the trace records the exception | None (no automated test) |
| QS-11 | Performance | A class of up to 66 candidates is tabulated | The marks load in one query, not one per student | None (no measurement in the repository) |
| QS-12 | Language | A report card is printed | The report card view reads the Bangla institution name from configuration | None (no automated test for the view) |

## Notes on the measures

- The repository has no load test and no measured response times. The specification
  notes a real risk of slow pages on results day (`school_college_erp_requirements.md`, section 17).
- The correctness scenarios QS-01 to QS-04 and QS-06 are the most tested part of the system.
- The security scenarios depend on code that has not been compiled in this repository
  (the web project needs Windows). Their status is unverified.
