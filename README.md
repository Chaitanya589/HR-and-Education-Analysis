# HR & Education Analytics Dashboard

An interactive **HR & Education Analytics Dashboard** built using Microsoft Power BI to analyze student enrollment, attendance, assessments, trainer performance, batch performance, and completion trends.

The project transforms raw educational data into meaningful insights through data cleaning, data modeling, DAX calculations, and interactive visualizations.

## Project Overview

Educational institutions need a centralized way to monitor student performance, enrollment trends, attendance, and trainer effectiveness.

This project provides a management-oriented dashboard to help stakeholders monitor key performance indicators and identify areas that may require attention.

## Dashboard Pages

### 1. Management Overview
- Overall enrollment and participation overview
- Key performance indicators
- High-level management insights

### 2. Enrollment and Course Trends
- Student enrollment analysis
- Course-wise enrollment trends
- Batch-level comparisons

### 3. Attendance and Assessments
- Attendance performance
- Assessment score analysis
- Student participation trends

### 4. Trainer and Batch Performance
- Trainer workload analysis
- Batch performance comparisons
- Trainer-level reporting

### 5. Completion and Placement
- Enrollment lifecycle analysis
- Completion tracking
- Placement eligibility monitoring, where supported by available data

## Key KPIs

- Total Enrollments
- Participating Enrollments
- Completed Enrollments
- Participation Rate
- Completion Rate
- Attendance Rate
- Average Assessment Score
- Trainer Workload
- Lifecycle Drop-offs

*Exact KPI availability and calculation logic should match the published PBIX file.*

## Dataset Description

The project uses the following datasets:

| Dataset | Description |
|---|---|
| Students | Student information |
| Courses | Course details |
| Trainers | Trainer information |
| Batches | Batch details |
| Enrollments | Student enrollment records |
| Attendance_Raw | Attendance records |
| Assessments_Raw | Assessment records |

## Data Model

The project follows a dimensional modeling approach.

- Fact tables: Enrollments, Attendance, Assessments
- Dimension tables: Students, Courses, Trainers, Batches, Date
- Attendance and assessment facts are modeled separately.
- Shared dimensions support analysis across multiple business areas.
- Fact tables are not directly joined to each other.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- CSV Datasets
- SQL (where applicable)

## DAX Measures

The project includes measures for:

- Enrolled
- Participating Enrollments
- Completed Enrollments
- Participation Rate
- Completion Rate
- Lifecycle Stages and Counts
- Lifecycle Drop-offs

## Business Objectives

1. Monitor student enrollment and participation.
2. Analyze attendance and assessment performance.
3. Compare course and batch performance.
4. Monitor trainer workload.
5. Track student completion trends.
6. Support management reporting and data-driven decisions.

## Repository Structure

```text
HR-Education-Analytics-PowerBI/
│
├── Dataset/
│   ├── Students.csv
│   ├── Courses.csv
│   ├── Trainers.csv
│   ├── Batches.csv
│   ├── Enrollments.csv
│   ├── Attendance_Raw.csv
│   └── Assessments_Raw.csv
│
├── Screenshots/
│
├── Documentation/
│
├── HR and Education.pbix
│
└── README.md
```

## How to Use

1. Clone or download this repository.
2. Open `HR and Education.pbix` using Power BI Desktop.
3. If prompted, update the dataset source paths.
4. Refresh the data.
5. Explore the interactive dashboard pages.

## Project Outcomes

This project demonstrates practical skills in:

- Data preparation and transformation
- Data modeling
- DAX calculations
- KPI development
- Interactive dashboard design
- Educational performance analysis
- Management reporting

## Author

**Chaitanya Vijay Patil**

GitHub: https://github.com/Chaitanya589

---

*Developed as a Data Analytics portfolio project using Microsoft Power BI.*