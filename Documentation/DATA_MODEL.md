# Data Model – HR & Education Analytics

## 1. Overview

This Power BI project uses a dimensional data model to analyze student enrollment, attendance, assessments, trainer workload, batch performance, and completion-related indicators.

The model separates transactional data from descriptive data so that different areas of the education process can be analyzed using shared dimensions.

## 2. Tables in the Data Model

### Fact Tables

| Table | Purpose |
|---|---|
| `Fact_Enrollments` | Stores student enrollment records used for enrollment and lifecycle analysis. |
| `Fact_Attendance_Raw` | Stores attendance records used to analyze student attendance and participation. |
| `Fact_Assessments_Raw` | Stores assessment records used to analyze student scores and assessment activity. |

### Dimension Tables

| Table | Purpose |
|---|---|
| `Dim_Students` | Contains student-related attributes used for student-level analysis. |
| `Dim_Courses` | Contains course information used for course comparisons. |
| `Dim_Trainers` | Contains trainer information used for trainer workload analysis. |
| `Dim_Batches` | Contains batch information used for batch-level analysis. |
| `Date` | Provides date-related fields for time-based analysis. |

### Measures Table

`DAX Measures` is used to organize the report's DAX measures, including enrollment, attendance, assessment, completion, and placement-related calculations.

## 3. Modeling Approach

The project follows a dimensional modeling approach.

- Enrollment, attendance, and assessment data are maintained in separate fact tables.
- Student, course, trainer, batch, and date information is organized into dimension tables.
- Shared dimensions support analysis across relevant business areas.
- Fact tables are kept separate rather than directly joined to one another.

## 4. Relationship Design

The model uses dimension tables to filter and analyze fact records.

The intended relationship design should be documented from the actual Power BI Model view. Record the following for each relationship:

- From table and column
- To table and column
- Cardinality
- Cross-filter direction
- Active or inactive status

**Note:** Confirm the exact relationship columns and settings in Power BI Desktop before publishing this documentation.

## 5. Benefits of the Model

- Supports analysis across multiple education-related processes.
- Keeps attendance and assessment records separate.
- Organizes calculations in a dedicated measures table.
- Makes it easier to create reusable DAX measures.
- Supports filtering by student, course, trainer, batch, and date.

## 6. Validation

The model should be checked for:

- Correct key columns and matching data types.
- Appropriate one-to-many relationships where applicable.
- Unintended many-to-many relationships.
- Ambiguous filter paths.
- Correct date relationships for time-based calculations.

