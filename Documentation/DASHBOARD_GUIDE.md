# Dashboard Guide – HR & Education Analytics

## 1. Overview

The **HR & Education Analytics** dashboard is built in Microsoft Power BI to track the complete student lifecycle—from admission and enrollment through attendance, assessment performance, course completion, trainer workload, and placement eligibility.

The report is organized into structured, interactive pages designed for executive review, academic monitoring, and operational decision-making.

## 2. Report Pages

### Page 1: Management Overview
**Purpose:** Provides an executive-level snapshot of institutional health, enrollment volume, and overall outcomes.

- **KPI Cards:** Total Students, Total Enrollments, Attendance Rate, Average Score, Completion Rate, Placement Eligible Count.
- **Visuals:** Monthly Enrollment Trend, Total Enrollments by Course, Completion Rate by Year, Students by Lead Source, Average Score by Course, and Enrollments by Batch Mode.
- **Business Use:** Helps leadership monitor enrollment growth, acquisition channels, and macro-level completion health.

### Page 2: Student Performance & Risk
**Purpose:** Tracks academic engagement, assessment discipline, and identifies students who require timely academic intervention.

- **KPI Cards:** Attendance Rate, Average Score, Pass Rate, Missing Submission Rate, Placement Eligible Count, Students Needing Intervention.
- **Visuals:**
  - *Attendance vs. Average Score Scatter Chart* (with 70% attendance and 50% score reference lines).
  - *Performance by Module* (Clustered Bar Chart comparing Average Score and Pass Rate across Power BI, SQL, Python, ML, Excel, Statistics, and Deployment).
  - *Submission Discipline by Assessment Type* (100% Stacked Bar Chart across Quiz, Project Review, Mock Interview, Module Test, and Final Exam).
  - *Monthly Attendance & Score Trend* (Line and Clustered Column Chart).
  - *Attendance Status Breakdown* (Donut Chart).
  - *Student Intervention Table* (Detailed student-level table with conditional formatting for `High Risk`, `Needs Attention`, and `On Track`).
- **Business Use:** Enables trainers and coordinators to proactively flag at-risk students before drop-off occurs.

### Page 3: Course, Batch & Trainer Analysis
**Purpose:** Evaluates program effectiveness, delivery modes, cohort retention, and trainer workload distribution.

- **KPI Cards:** Total Courses, Total Batches, Avg Batch Size, Cohort Completion %, Trainer Workload (Students), Total Revenue.
- **Visuals:**
  - *Course Performance* (Enrollments vs. Cohort Completion % Combo Chart).
  - *Delivery Mode Comparison* (Online vs. Offline vs. Hybrid across Completion %, Attendance Rate, and Drop-off Rate).
  - *Trainer Workload vs. Outcomes* (Scatter Chart comparing assigned students, batch count, and average score by trainer specialization).
  - *Cohort Completion Trend* (Line Chart tracking Completion % and Drop-off Rate over time).
  - *Revenue by Course Track* (Bar Chart / Treemap).
  - *Batch & Trainer Detail Table* (Granular comparison of every batch, course, trainer, and mode).
- **Business Use:** Helps operations teams balance trainer workloads, optimize batch sizes, and compare delivery mode effectiveness.

### Page 4: Insights, Recommendations & Data Quality
**Purpose:** Summarizes key evidence-based findings, actionable recommendations, placement eligibility assumptions, and data-cleaning audit logs.

- **Content:** Data-quality exception summary (duplicates removed, null/unmatched keys isolated, text standardization rules), documented placement eligibility criteria (≥70% Attendance, ≥1 Completed Project Review, ≥4 Completed Mock Interviews), 8 key insights, and 5 actionable recommendations.
- **Business Use:** Translates dashboard metrics into clear, transparent business actions for stakeholders.

## 3. Interactivity & Navigation

- **Global Slicers:** Course Name (`Dim_Courses[CourseName]`), Track (`Dim_Courses[Track]`), Batch ID (`Dim_Batches[BatchID]`), Delivery Mode (`Dim_Batches[Mode]`), Trainer Name (`Dim_Trainers[TrainerName]`), Enrollment Status (`Fact_Enrollments[EnrollmentStatus]`), and Date (`Date[Month-Year]`).
- **Cross-Filtering:** Clicking any course, trainer, batch, or module dynamically filters all KPIs and visuals on the page.
- **Conditional Formatting:** Color-coded status indicators highlight high-risk students, low-completion batches, and high drop-off rates.

## 4. Intended Audience

- Education Management & Leadership
- Academic & Training Operations Teams
- Course Coordinators & Program Managers
- Trainer Management & Placement Cells