# 10. Quality requirements

This section lists the quality goals as a tree and as measurable scenarios. The goals and their priority are in [section 1](01-introduction-and-goals.md). Each scenario names its related NFR in the [traceability matrix](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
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

The tree lists goals from the specification and the code. Only the scenarios below have a measure, and only where the repository states one.

## Quality scenarios

| ID | Quality | Scenario (source, stimulus, response) | Measure | Related requirement | Verification |
|----|---------|----------------------------------------|---------|---------------------|--------------|
| QS-01 | Correctness | A candidate has one compulsory subject at 32 out of 100. The result is F and the GPA is 0.00, whatever the other subjects | Band F is 0 to 32 percent | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-09 | `src/SchoolErp.Domain.Tests/GradingTests.cs` |
| QS-02 | Correctness | A candidate has an optional fourth subject at 5.00. The bonus above 2.00 is added, the divisor excludes that subject, and the GPA never exceeds 5.00 | GPA cap 5.00 | FR-10 | `src/SchoolErp.Domain.Tests/GradingTests.cs` |
| QS-03 | Correctness | A GPA is 4.999. The published GPA is 4.99 (truncated, not rounded) | Two decimal places, truncated | FR-10 | `src/SchoolErp.Domain.Tests/GradingTests.cs` |
| QS-04 | Correctness | Attendance is 70 percent. The candidate is eligible; below 70 is not | Threshold 70 percent | FR-07 | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` |
| QS-05 | Correctness | Two admissions happen in the same moment. Each receives a different identifier, and no identifier is reused | Target not defined in code; locking is in the procedure | FR-01 | None (the procedure has not been run; see [risks](11-risks-and-technical-debt.md), R-02) |
| QS-06 | Correctness | A fee waiver is 100 percent. Nothing is payable, and gross equals discount | Waiver 100 percent | FR-14 | `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs` |
| QS-07 | Security | Five wrong passwords for one account | Lock for 15 minutes after 5 failures | NFR-01 | None (no automated test) |
| QS-08 | Security | A user opens a page for a role they do not have | Refused by the authorisation filter | FR-19 | None (no automated test) |
| QS-09 | Security | A module is switched off and its URL is opened | Redirect to the module-disabled page | FR-18 | None (no automated test) |
| QS-10 | Security | An unhandled error happens for a parent | Generic error page; the trace records the exception | NFR-02 | None (no automated test) |
| QS-11 | Performance | A class is tabulated | Marks load in one query, not one per student. No measured time | NFR-03 | None (no measurement in the repository) |
| QS-12 | Language | A receipt or report card is printed | Institution name read from configuration | NFR-04 | None (no automated test for the views) |

## Notes on the measures

- The repository has no load test and no measured response times. The specification notes a real risk of slow pages on results day (`school_college_erp_requirements.md`, section 17).
- The correctness scenarios QS-01 to QS-04 and QS-06 are the most tested part of the system. The tests cover the domain library only.
- The security scenarios depend on web code that has not been compiled in this repository, because the web project needs Windows. Their status is unverified.

**Evidence:** `src/SchoolErp.Domain.Tests/GradingTests.cs`, `src/SchoolErp.Domain.Tests/IdentityAndFeeTests.cs`, `src/SchoolErp.Web/Controllers/AccountController.cs`, `src/SchoolErp.Web/Services/ExamService.cs`, `school_college_erp_requirements.md`
