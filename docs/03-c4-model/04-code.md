# C4 Level 4: Code, Domain Library

This diagram shows the main classes of the Domain Library and how they relate. It is for developers who change the rules. The EF entities are not drawn here; they are listed in [arc42 section 8](../02-arc42/08-crosscutting-concepts.md#persistence).

```mermaid
classDiagram
    class GradeScale {
        +decimal PassPercent
        +decimal MaxGpa
        +BandFor(percent)
        +Truncate2(value)
    }
    class GradeBand {
        +decimal MinPercent
        +decimal MaxPercent
        +string Letter
        +decimal GradePoint
        +string Remark
    }
    class SubjectMark {
        +string Code
        +decimal FullMarks
        +decimal? Obtained
        +bool IsOptional
    }
    class ResultCalculator {
        +Compute(marks) TermResult
    }
    class TermResult {
        +decimal Gpa
        +string Letter
        +bool Passed
        +decimal TotalMarks
    }
    class SubjectResult {
        +string Letter
        +decimal? GradePoint
        +bool? Passed
    }
    class ResultRanker {
        +Rank(entries)
    }
    class StudentIdentifier {
        +int MonthlyCapacity
        +string Format
        +Create(admissionDate, serial)
        +Parse(studentId)
        +IsValid(studentId)
    }
    class AttendanceCalculator {
        +int BoardEligibilityThreshold
        +Summarise(records) AttendanceSummary
    }
    class AttendanceSummary {
        +decimal Percent
        +bool IsEligible
        +int Shortfall
    }
    class FeeCalculator {
        +decimal LateFinePerMonth
        +decimal LateFineCap
        +LateFine(monthsOverdue)
        +ApplyWaiver(gross, waiver) WaiverApplication
    }
    class Waiver {
        +string Code
        +decimal Percent
    }

    GradeScale "1" *-- "many" GradeBand : bands
    ResultCalculator ..> GradeScale : uses
    ResultCalculator ..> SubjectMark : reads
    ResultCalculator ..> TermResult : returns
    TermResult "1" *-- "many" SubjectResult : rows
    ResultRanker ..> TermResult : ranks
    AttendanceCalculator ..> AttendanceSummary : returns
    FeeCalculator ..> Waiver : applies
```

## Notes

- `GradeScale` holds the default bands: 80 to 100 is A+ (5.00), 70 to 79 is A, down to 0 to 32 which is F. The published GPA is truncated to two places, never rounded (`src/SchoolErp.Domain/Grading/GradeScale.cs`).
- `ResultCalculator.Compute` makes one failed compulsory subject fail the whole term and sets GPA to 0.00. The optional subject adds only its grade points above 2.00, spread over the compulsory divisor (`src/SchoolErp.Domain/Grading/ResultCalculator.cs`).
- `StudentIdentifier` builds the YYMMSSSS form, with a monthly capacity of 9,999 serials (`src/SchoolErp.Domain/Identity/StudentIdentifier.cs`).
- `AttendanceCalculator` uses a board threshold of 70 percent (`src/SchoolErp.Domain/Attendance/AttendanceCalculator.cs`).
- `FeeCalculator` applies a late fine of 20 per overdue month, capped at 200 (`src/SchoolErp.Domain/Fees/FeeCalculator.cs`).

**Evidence:** `src/SchoolErp.Domain/Grading/GradeScale.cs`, `src/SchoolErp.Domain/Grading/ResultCalculator.cs`, `src/SchoolErp.Domain/Identity/StudentIdentifier.cs`, `src/SchoolErp.Domain/Attendance/AttendanceCalculator.cs`, `src/SchoolErp.Domain/Fees/FeeCalculator.cs`
