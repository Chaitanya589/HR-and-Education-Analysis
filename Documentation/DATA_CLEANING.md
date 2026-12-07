# Data Cleaning and Transformation

## 1. Overview

Data preparation is an important stage of the HR & Education Analytics project. The source data is provided through CSV datasets and is loaded into Power BI for transformation, modeling, and analysis.

Power Query is used as the data preparation environment.

## 2. Source Datasets

The project uses the following datasets:

| Dataset | Purpose |
|---|---|
| Students | Student information |
| Courses | Course details |
| Trainers | Trainer information |
| Batches | Batch details |
| Enrollments | Student enrollment records |
| Attendance_Raw | Attendance records |
| Assessments_Raw | Assessment records |

## 3. Data Preparation Workflow

The following checks and transformations form the data preparation checklist for this project. Include each item as completed only if it was actually performed.

### 3.1 Data Import
- Import the CSV files into Power BI Desktop.
- Review the imported tables and column names.
- Check whether the expected datasets have loaded correctly.

### 3.2 Data Type Validation
- Check date columns.
- Check numeric columns such as scores and counts.
- Check text columns such as names, categories, and statuses.
- Correct data types where necessary.

### 3.3 Data Quality Checks
Review the datasets for:

- Missing or blank values.
- Duplicate records.
- Inconsistent text formats.
- Invalid or unexpected values.
- Incorrect date or numeric formats.

### 3.4 Transformation
Document the transformations actually applied, such as:

- Removing unnecessary columns.
- Renaming columns for clarity.
- Replacing or handling null values.
- Removing duplicates where appropriate.
- Standardizing text values.
- Creating or modifying calculated columns where required.

## 4. Fact and Dimension Preparation

The prepared data is organized into separate fact and dimension tables.

**Fact tables**
- Fact_Enrollments
- Fact_Attendance_Raw
- Fact_Assessments_Raw

**Dimension tables**
- Dim_Students
- Dim_Courses
- Dim_Trainers
- Dim_Batches
- Date

## 5. Data Quality Considerations

Data quality affects the accuracy of dashboard KPIs. Special attention should be given to:

- Consistent student and batch identifiers.
- Valid date values.
- Correct assessment score formats.
- Consistent attendance status values.
- Duplicate enrollment or attendance records.
- Missing values that could affect calculations.

## 6. Final Validation

Before using the prepared data in report visuals:

1. Review the Power Query preview.
2. Confirm column names and data types.
3. Check row counts before and after transformations.
4. Confirm that relationships can be created using matching keys.
5. Refresh the report and verify important KPIs.

## 7. Tools Used

- Microsoft Power BI Desktop
- Power Query Editor
- CSV source files

**Note:** This document describes the data preparation workflow and checks. Update it to reflect the transformations actually applied in the final PBIX file.