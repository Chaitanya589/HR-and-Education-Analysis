# DAX Measures – HR & Education Analytics

## 1. Overview

DAX (Data Analysis Expressions) is used in this project to calculate key performance indicators and support interactive analysis in Power BI.

The measures are organized in the `DAX Measures` table.

## 2. Measures Identified in the Report

The following measures are referenced by visuals in the PBIX report.

| Measure | Business Purpose |
|---|---|
| Total Students | Counts students included in the analysis. |
| Total Enrollments | Measures the number of enrollment records. |
| Active Enrollments | Tracks enrollments classified as active by the model's logic. |
| Completed Enrollments | Tracks enrollments classified as completed. |
| Completion Rate | Measures completion as defined by the project's DAX logic. |
| Attendance Rate | Measures attendance performance using the project's attendance calculation. |
| Present Sessions | Counts sessions recorded as present. |
| Total Attendance Records | Counts attendance records. |
| Average Score | Calculates the average assessment score. |
| Average Score by Batch | Supports comparison of average scores across batches. |
| Total Assessment Records | Counts assessment records. |
| Trainer Workload | Measures trainer workload using the project's calculation. |
| Completed Mock Interviews | Counts mock interviews classified as completed. |
| Placement Eligibility Count | Counts students classified as placement eligible. |
| Placement Eligibility Status | Displays an eligibility classification. |
| Intervention Risk | Identifies students flagged for intervention using the project's logic. |
| Missing Submission Rate | Measures missing submissions using the project's calculation. |
| Average Enrollments per Student | Measures average enrollments per student. |

## 3. KPI Categories

### Enrollment
- Total Students
- Total Enrollments
- Active Enrollments
- Completed Enrollments
- Average Enrollments per Student

### Attendance
- Attendance Rate
- Present Sessions
- Total Attendance Records

### Assessment
- Average Score
- Average Score by Batch
- Total Assessment Records

### Trainer and Batch Analysis
- Trainer Workload
- Average Score by Batch

### Completion and Placement
- Completion Rate
- Placement Eligibility Count
- Placement Eligibility Status
- Completed Mock Interviews
- Intervention Risk
- Missing Submission Rate

## 4. DAX Formula Documentation

For each measure, record its exact formula from Power BI Desktop.


**Used in:** Management Overview and other relevant report visuals.

Repeat this format for the other measures listed above.

## 5. Validation

Before publishing, verify:

- Each measure returns the expected result.
- Percentage measures use the correct numerator and denominator.
- Blank values are handled appropriately.
- Totals behave correctly under slicers and filters.
- Measures respond correctly to student, course, trainer, batch, and date filters where applicable.

**Note:** Measure descriptions in this document explain their report purpose. The exact business rules and calculation logic are determined by the DAX formulas in the PBIX file.