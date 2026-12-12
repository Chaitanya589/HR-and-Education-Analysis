# DAX Measures Dictionary – HR & Education Analytics

## 1. Overview

All analytical calculations are stored in the dedicated **`DAX Measures`** table. Measures use `DIVIDE()` for safe division (preventing divide-by-zero errors) and explicit denominators for transparent reconciliation.

## 2. Enrollment & Revenue Measures

### Total Students
```dax
Total Students = 
DISTINCTCOUNT('Dim_Students'[StudentID])

Total Enrollments = 
DISTINCTCOUNT('Fact_Enrollments'[EnrollmentID])

Active Enrollments = 
CALCULATE(
    DISTINCTCOUNT('Fact_Enrollments'[EnrollmentID]),
    'Fact_Enrollments'[EnrollmentStatus] = "Active"
)

Completed Enrollments = 
CALCULATE(
    DISTINCTCOUNT('Fact_Enrollments'[EnrollmentID]),
    'Fact_Enrollments'[EnrollmentStatus] = "Completed"
)

Completion Rate = 
DIVIDE([Completed Enrollments], [Total Enrollments], 0)

Drop-off Rate = 
VAR DroppedCount =
    CALCULATE(
        DISTINCTCOUNT('Fact_Enrollments'[EnrollmentID]),
        'Fact_Enrollments'[EnrollmentStatus] = "Dropped"
    )
RETURN
DIVIDE(DroppedCount, [Total Enrollments], 0)

Total Revenue = 
SUM('Fact_Enrollments'[FeeAgreed])

Total Attendance Records = 
COUNTROWS('Fact_Attendance_Raw')

Present Sessions = 
CALCULATE(
    COUNTROWS('Fact_Attendance_Raw'),
    'Fact_Attendance_Raw'[AttendanceStatus] = "Present"
)