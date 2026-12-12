# HR & Education Analytics Dashboard

An interactive **HR & Education Analytics Dashboard** built in **Microsoft Power BI** to track the complete student lifecycle—from admission and enrollment through attendance, assessment performance, course completion, trainer workload, and placement eligibility.

This end-to-end project transforms raw, messy educational datasets into actionable business insights using **Power Query**, **Dimensional Data Modeling**, **DAX**, and interactive report design.

---

## Dashboard Screenshots

### 1. Management Overview
![Management Overview](Screenshots/Management-Overview.png)

### 2. Student Performance & Risk
![Student Performance & Risk](Screenshots/Student-Performance.png)

### 3. Course, Batch & Trainer Analysis
![Course, Batch & Trainer Analysis](Screenshots/Course%20&%20Batch%20Analysis.png)

### 4. Data Model View
![Data Model View](Screenshots/Data%20Model.png)

---

## Project Overview

Educational institutions need a unified view of student engagement, academic performance, and operational efficiency. This dashboard enables management, trainers, and academic coordinators to:

- Monitor enrollment growth across courses, tracks, delivery modes, and lead sources.
- Track attendance rates, assessment scores, pass rates, and missing submissions.
- Proactively identify at-risk students needing academic intervention.
- Evaluate trainer workloads alongside batch sizes and student outcomes.
- Measure placement eligibility using explicit, auditable business rules.

---

## Report Pages

1. **Management Overview** – Executive KPIs (`Total Students`, `Total Enrollments`, `Attendance Rate`, `Average Score`, `Completion Rate`, `Placement Eligible Count`), monthly enrollment trends, and lead-source breakdown.
2. **Student Performance & Risk** – Attendance vs. Score correlation scatter plot, module difficulty comparison, submission discipline by assessment type, and a conditionally formatted **Student Intervention Table** (`High Risk`, `Needs Attention`, `On Track`).
3. **Course, Batch & Trainer Analysis** – Course enrollments vs. completion rate, Online/Offline/Hybrid mode comparison, cohort completion trends, revenue by track, and trainer workload vs. student outcomes.
4. **Insights, Recommendations & Data Quality** – Summary of cleaned anomalies, documented placement eligibility assumptions, key analytical findings, and actionable recommendations.

---

## Key KPIs & DAX Measures

All calculations are organized in a dedicated **`DAX Measures`** table:

- **Enrollment & Lifecycle:** `Total Students`, `Total Enrollments`, `Active Enrollments`, `Completed Enrollments`, `Completion Rate`, `Drop-off Rate`, `Total Revenue`
- **Attendance & Engagement:** `Total Attendance Records`, `Present Sessions`, `Attendance Rate`
- **Assessment Performance:** `Total Assessment Records`, `Average Score`, `Pass Rate`, `Missing Submission Rate`
- **Course, Batch & Trainer:** `Total Courses`, `Total Batches`, `Total Trainers`, `Avg Batch Size`, `Trainer Workload (Batches)`, `Trainer Workload (Students)`
- **Placement & Risk:** `Placement Eligible Count` *(≥70% Attendance, ≥4 Mock Interviews, ≥1 Project Review)*, `Students Needing Intervention`, `Intervention Status`

---

## Dataset & Data Cleaning Summary

| Source File | Power BI Table | Raw Rows | Key Cleaning Performed |
|---|---|---|---|
| `Students.csv` | `Dim_Students` | 3,200 | Verified unique `StudentID` and date types |
| `Courses.csv` | `Dim_Courses` | 12 | Validated fee currency and track categories |
| `Trainers.csv` | `Dim_Trainers` | 25 | Verified unique `TrainerID` and specializations |
| `Batches.csv` | `Dim_Batches` | 55 | Validated start dates, modes, and statuses |
| `Enrollments.csv` | `Fact_Enrollments` | 3,200 | Validated `EnrollmentID` keys and statuses |
| `Attendance_Raw.csv` | `Fact_Attendance_Raw` | 60,100 | Removed 100 duplicate IDs, trimmed/standardized text, isolated null/unmatched keys |
| `Assessments_Raw.csv` | `Fact_Assessments_Raw` | 14,040 | Removed 40 duplicate IDs, standardized types/modules/statuses, isolated null/unmatched keys |

---

## Data Model

The report uses a **constellation (multi-fact star/snowflake) schema**:

- **Fact Tables:** `Fact_Enrollments`, `Fact_Attendance_Raw`, `Fact_Assessments_Raw`
- **Dimension Tables:** `Dim_Students`, `Dim_Courses`, `Dim_Trainers`, `Dim_Batches`, `Date`
- **Design Rule:** Attendance and Assessment facts are kept separate and never joined directly, preventing fan-out and inflated aggregations.

---

## Repository Structure

```text
HR-and-Education-Analysis/
├── Dataset/
│   ├── Students.csv
│   ├── Courses.csv
│   ├── Trainers.csv
│   ├── Batches.csv
│   ├── Enrollments.csv
│   ├── Attendance_Raw.csv
│   └── Assessments_Raw.csv
├── Documentation/
│   ├── DASHBOARD_GUIDE.md
│   ├── DATA_CLEANING.md
│   ├── DATA_MODEL.md
│   ├── DAX_MEASURES.md
│   └── PROJECT_SETUP.md
├── Screenshots/
│   ├── Management-Overview.png
│   ├── Student-Performance.png
│   ├── Course & Batch Analysis.png
│   └── Data Model.png
├── HR and Education.pbix
└── README.md

## Author

**Chaitanya Vijay Patil**

GitHub: https://github.com/Chaitanya589

---

*Developed as a Data Analytics portfolio project using Microsoft Power BI.*