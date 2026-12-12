# Data Cleaning and Transformation – HR & Education Analytics

## 1. Overview

Raw operational data from seven CSV files was profiled, cleaned, and transformed using **Power Query Editor** in Microsoft Power BI Desktop prior to dimensional modeling. All transformations follow reproducible steps to ensure accurate KPI aggregation and referential integrity.

## 2. Source Dataset Inventory

| Source File | Target Power BI Table | Raw Rows | Columns | Table Role |
|---|---|---|---|---|
| `Students.csv` | `Dim_Students` | 3,200 | 6 | Dimension |
| `Courses.csv` | `Dim_Courses` | 12 | 4 | Dimension |
| `Trainers.csv` | `Dim_Trainers` | 25 | 3 | Dimension |
| `Batches.csv` | `Dim_Batches` | 55 | 6 | Dimension |
| `Enrollments.csv` | `Fact_Enrollments` | 3,200 | 6 | Fact |
| `Attendance_Raw.csv` | `Fact_Attendance_Raw` | 60,100 | 5 | Fact |
| `Assessments_Raw.csv` | `Fact_Assessments_Raw` | 14,040 | 7 | Fact |

## 3. Data Quality Audit Log

Profiling of the raw datasets confirmed clean dimension and enrollment tables (`0` nulls and `0` duplicates across `Students`, `Courses`, `Trainers`, `Batches`, and `Enrollments`), while `Attendance_Raw` and `Assessments_Raw` contained deliberate operational anomalies:

| Table | Issue Identified | Affected Rows | Treatment Applied in Power Query | Rationale & Impact |
|---|---|---|---|---|
| `Attendance_Raw` | Exact duplicate attendance records (`AttendanceID`) | 100 | Removed duplicates based on `AttendanceID` (60,100 → 60,000 rows). | Prevents inflated session counts and distorted Attendance Rates. |
| `Attendance_Raw` | Inconsistent casing & whitespace in `AttendanceStatus` (e.g., `" Present "`, `"PRESENT"`, `"present"`) | 935 | Applied `Text.Trim` and `Text.Proper` to standardize into `Present`, `Absent`, `Late`, `Excused`. | Ensures accurate status grouping and DAX filter matching. |
| `Attendance_Raw` | Inconsistent casing & whitespace in `Module` (e.g., `" ML "`, `"power bi"`, `"PYTHON"`) | 861 | Applied `Text.Trim` and standardized values (`Power BI`, `SQL`, `ML`, `Python`, `Excel`, `Statistics`, `Deployment`). | Prevents duplicate category bars in module visuals. |
| `Attendance_Raw` | Missing `EnrollmentID`, `Module`, or `AttendanceStatus` | 340 (`EnrollmentID`), 310 (`Module`), 368 (`Status`) | Flagged/isolated missing keys in exception review; replaced blank categories with `"Unknown"` where retained. | Preserves auditability without corrupting valid denominators. |
| `Attendance_Raw` | Unmatched `EnrollmentID` (not found in `Enrollments`) | 654 | Isolated unmatched foreign keys in an exception table prior to modeling. | Enforces referential integrity with `Fact_Enrollments`. |
| `Assessments_Raw` | Exact duplicate assessment records (`AssessmentID`) | 40 | Removed duplicates based on `AssessmentID` (14,040 → 14,000 rows). | Prevents double-counting assessments and skewing Average Score. |
| `Assessments_Raw` | Inconsistent casing & whitespace in `SubmissionStatus` | 234 | Applied `Text.Trim` and `Text.Proper` (`Submitted`, `Late`, `Missing`). | Ensures accurate Pass Rate and Missing Submission Rate calculations. |
| `Assessments_Raw` | Inconsistent casing & whitespace in `AssessmentType` | 243 | Applied `Text.Trim` and `Text.Proper` (`Quiz`, `Project Review`, `Mock Interview`, `Module Test`, `Final Exam`). | Required for exact Placement Eligibility mock interview and project counts. |
| `Assessments_Raw` | Inconsistent casing & whitespace in `Module` | 193 | Applied `Text.Trim` and standardized module naming. | Ensures clean cross-filtering between Attendance and Assessments. |
| `Assessments_Raw` | Missing `EnrollmentID`, `AssessmentType`, `Module`, or `SubmissionStatus` | 85 (`EnrollmentID`), 100 (`Type`), 89 (`Module`), 98 (`Status`) | Isolated missing keys for exception reporting; labeled null text attributes as `"Unknown"`. | Prevents blank entries from distorting dashboard charts. |
| `Assessments_Raw` | Unmatched `EnrollmentID` (not found in `Enrollments`) | 156 | Routed orphan records to exception review. | Maintains strict many-to-one key integrity. |

## 4. Standardization & Data Type Validation

- **Dates:** Standardized `AdmissionDate`, `StartDate`, `EnrollmentDate`, `SessionDate`, and `AssessmentDate` to `Date` type (`YYYY-MM-DD`, spanning `2024-01-01` to `2026-09-30`).
- **Numeric Fields:** Verified `Fee` and `FeeAgreed` as Whole Number / Currency and `Score` as Decimal Number (`0.0` to `100.0`).
- **Text Fields:** Trimmed leading/trailing spaces and standardized capitalization across all categorical columns.

## 5. Final Validation Checklist

1. Verified zero duplicate primary keys across all dimension tables (`StudentID`, `CourseID`, `TrainerID`, `BatchID`) and `Fact_Enrollments` (`EnrollmentID`).
2. Confirmed standardized categorical values match exact DAX filter literals (`"Present"`, `"Missing"`, `"Completed"`, `"Mock Interview"`, `"Project Review"`).
3. Validated row counts before and after deduplication and exception handling.
4. Verified clean Power BI model refresh with zero load errors.