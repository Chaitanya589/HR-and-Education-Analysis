# Data Model – HR & Education Analytics

## 1. Overview

The Power BI data model follows a **constellation (multi-fact star/snowflake) dimensional architecture**. Transactional events (`Enrollments`, `Attendance`, and `Assessments`) are stored in separate fact tables connected through shared dimension tables. Direct fact-to-fact joins between `Attendance` and `Assessments` are strictly avoided to prevent fan-out and inflated counts.

## 2. Tables, Grain & Keys

### Fact Tables

| Table Name | Grain (One Row Per...) | Primary Key | Foreign Keys |
|---|---|---|---|
| `Fact_Enrollments` | One student enrollment in a batch | `EnrollmentID` | `StudentID`, `BatchID`, `EnrollmentDate` |
| `Fact_Attendance_Raw` | One student attendance event per session | `AttendanceID` | `EnrollmentID`, `SessionDate` |
| `Fact_Assessments_Raw` | One student assessment attempt/submission | `AssessmentID` | `EnrollmentID`, `AssessmentDate` |

### Dimension Tables

| Table Name | Grain (One Row Per...) | Primary Key | Foreign Keys / Attributes |
|---|---|---|---|
| `Dim_Students` | One unique student | `StudentID` | `StudentName`, `City`, `Education`, `AdmissionDate`, `LeadSource` |
| `Dim_Courses` | One unique course | `CourseID` | `CourseName`, `Track`, `Fee` |
| `Dim_Trainers` | One unique trainer | `TrainerID` | `TrainerName`, `Specialization` |
| `Dim_Batches` | One unique batch | `BatchID` | `CourseID` (FK), `TrainerID` (FK), `StartDate`, `Mode`, `Status` |
| `Date` | One calendar day (`2024-01-01` to `2026-12-31`) | `Date` | `Year`, `Quarter`, `Month`, `Month-Year`, `MonthNumber` |

### Dedicated Measures Table
- **`DAX Measures`**: Empty calculation table storing all KPI and analytical measures cleanly separated from source columns.

## 3. Normalization Summary (1NF, 2NF, 3NF)

- **1NF (First Normal Form):** Every column holds atomic values, each table has a defined primary key, and duplicate rows in `Attendance_Raw` and `Assessments_Raw` are eliminated.
- **2NF (Second Normal Form):** All non-key attributes depend fully on their table's primary key (e.g., student demographics live in `Dim_Students`, not repeated per attendance row).
- **3NF (Third Normal Form):** Transitive dependencies are separated into dedicated tables—`Dim_Batches` references `Dim_Courses` (`CourseID`) and `Dim_Trainers` (`TrainerID`) rather than duplicating course fees or trainer specializations across every batch or enrollment.

## 4. Relationship Design

| From Table (Many) | To Table (One) | Join Column | Cardinality | Cross-Filter Direction | Status |
|---|---|---|---|---|---|
| `Fact_Enrollments` | `Dim_Students` | `StudentID` | Many-to-One (`*:1`) | Single | Active |
| `Fact_Enrollments` | `Dim_Batches` | `BatchID` | Many-to-One (`*:1`) | Single | Active |
| `Dim_Batches` | `Dim_Courses` | `CourseID` | Many-to-One (`*:1`) | Single | Active |
| `Dim_Batches` | `Dim_Trainers` | `TrainerID` | Many-to-One (`*:1`) | Single | Active |
| `Fact_Attendance_Raw` | `Fact_Enrollments` | `EnrollmentID` | Many-to-One (`*:1`) | Single | Active |
| `Fact_Assessments_Raw` | `Fact_Enrollments` | `EnrollmentID` | Many-to-One (`*:1`) | Single | Active |
| `Fact_Enrollments` | `Date` | `EnrollmentDate` → `Date` | Many-to-One (`*:1`) | Single | Active |
| `Fact_Attendance_Raw` | `Date` | `SessionDate` → `Date` | Many-to-One (`*:1`) | Single | Inactive *(use `USERELATIONSHIP` if needed)* |
| `Fact_Assessments_Raw` | `Date` | `AssessmentDate` → `Date` | Many-to-One (`*:1`) | Single | Inactive *(use `USERELATIONSHIP` if needed)* |

## 5. Model Benefits & Validation

- **No Fact-to-Fact Inflation:** `Fact_Attendance_Raw` and `Fact_Assessments_Raw` never join directly; both filter cleanly via `Fact_Enrollments` and shared dimensions.
- **Single-Direction Filtering:** Eliminates ambiguous filter paths and circular dependencies.
- **Time Intelligence Ready:** Dedicated `Date` table marked as Date Table supports clean monthly and yearly trend analysis.