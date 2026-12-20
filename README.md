# HR-Analytics
# 👥 HR Attrition and Performance Analysis Dashboard

An interactive Power BI report that helps HR and business leaders understand why employees leave, where pay and performance do not line up, and how satisfaction relates to retention.

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Business Problem](#-business-problem)
3. [Objectives](#-objectives)
4. [Tech Stack](#-tech-stack)
5. [Data Model](#-data-model)
6. [How the Dashboard Answers the Business Problem](#-how-the-dashboard-answers-the-business-problem)
7. [Measures Used](#-measures-used)
8. [Key Insights](#-key-insights)
9. [Solutions and Recommendations](#-solutions-and-recommendations)
10. [Dashboard Review and Feedback](#-dashboard-review-and-feedback)
11. [Screenshots](#-screenshots)
12. [How to Use](#-how-to-use)
13. [Author](#-author)

---

## 🔎 Overview

This project analyzes a workforce of 1,470 employees across Human Resources, Sales and Technology. The report has five pages: Home, Executive, Attrition and Retention, The Value Matrix, and Performance and Satisfaction. Every page includes slicers for job role, gender, department, marital status, education and years at company, so leaders can filter to any group they care about.

### Headline Figures

| Metric |                 | Value |

| Total employees          | 1,470 |
| Active employees         | 1,233 |
| Employees who left       | 237 |
| Attrition rate           | 16.12% |
| Average salary           | 112.96K |
| Average job satisfaction | 3.43 |
| Average manager rating   | 3.47 |
| Average years at company | 4.56 |

## ❓ Business Problem

Losing employees is expensive. Every departure brings recruiting, onboarding and training costs, and a loss of knowledge and team stability. Leadership needs clear answers to questions that raw HR data cannot give quickly:

- How many people are leaving, and is the rate a concern?
- Which job roles, groups and tenure bands lose the most people?
- Is pay fair across roles and education levels, and does it relate to who leaves?
- Are employees satisfied, and do performance and manager ratings show warning signs?
- Where should HR focus limited time and budget first?

## 🎯 Objectives

- Give leadership a single view of workforce size, attrition and pay
- Pinpoint the roles and employee groups with the highest attrition
- Compare compensation by role, education level and field of study
- Track performance, job satisfaction and manager ratings over time
- Turn the findings into practical retention actions

## 🛠️ Tech Stack

| Tool |              | Purpose |
| Power BI Desktop    | Report design and visualization |
| Power Query         | Data cleaning and transformation |
| DAX                 | Calculated measures held in a dedicated Measure_Table |
| Data Modeling       | Relationships between the employee table and lookup tables |
| .pbix               | Report file |

## 🗂️ Data Model

The model separates employee records from lookup tables so that filters work across every page.

| Table|            | Role |
| Employee          | Main table with one row per employee |
| DimDate           | Date table used for yearly trends |
| EducationLevel    | Education lookup |
| PerformanceRating | Performance review records |
| RatingLevel       | Rating scale lookup |
| SatisfiedLevel    | Satisfaction scale lookup |
| Measure_Table     | Holds all DAX measures |

> [Add the source of your dataset here.]

## 🧭 Dashboards Answering Business Problems:

### Problem 1: How big is the workforce, and how many people have left?
Page: Executive

The overview shows 1,470 total employees, 1,233 active employees and a 16.12% attrition rate next to the 112.96K average salary. Charts break the workforce down by gender, department and by state and department. Technology is the largest department, followed by Sales, with Human Resources the smallest. California holds the largest share of employees.

### Problem 2: Who is leaving?
Page: Attrition and Retention

The page shows 237 leavers and a 16.12% rate. A job role table lists attrition by role, a bar chart splits attrition by marital status, and a line chart shows headcount by years at company. This makes it clear where attrition is concentrated instead of treating it as one company-wide number.

### Problem 3: Is pay fair and competitive?
Page: The Value Matrix

A table lists headcount, average salary and average tenure for every job role. A column chart compares average salary by education level and department, and a treemap shows average salary by job role and education field. Together they show whether pay follows role, education and tenure, and where it does not.

### Problem 4: Are employees satisfied and performing?
Page: Performance and Satisfaction

KPI cards show average job satisfaction, manager rating and tenure. A gauge and a yearly line chart track average performance. A bar chart counts employees reviewed at each satisfaction level, and a scatter chart compares manager rating with job satisfaction by gender. This links the human side of the data to the retention problem.

## 📐 Measures Used

| Measure|             | What it shows |
| Total Employees      | Headcount |
| Active Employees     | Employees still with the company |
| Attrition Count      | Number of employees who left |
| Attrition Rate (%)   | Leavers as a share of total employees |
| Average Salary       | Mean salary of the selected group |
| Avg Job Satisfaction | Mean job satisfaction score |
| Avg Manager Rating   | Mean rating given to managers |
| Avg Performance      | Mean performance rating |
| Avg Years at Company | Mean tenure |
| Employees_Reviewed   | Employees with a performance review |

> [Add the DAX formulas here if you want to include them.]

## 📈 Key Insights

### Attrition is concentrated in a few roles

| Job role|                 | Attrition rate |

| Sales Representative      | 39.76% |
| Recruiter                 | 37.50% |
| Data Scientist            | 23.75% |
| Sales Executive           | 17.43% |
| Software Engineer         | 15.99% |
| HR Executive              | 10.71% |
| Machine Learning Engineer | 6.85% |
| Senior Software Engineer  | 6.82% |
| Manager                   | 5.41% |
| Engineering Manager       | 2.67% |

The company average is 16.12%, so Sales Representatives and Recruiters lose employees at more than double the average, and Data Scientists lose almost one in four.

### Other findings

- Single employees account for the highest attrition count, followed by married employees. Divorced employees have the lowest.
- Headcount falls with tenure, from around 190 employees at the start to around 100 near year seven, with a slight recovery after that.
- Pay rises with seniority and education. Managers and senior leaders earn several times more than individual contributors, and doctorate and master's holders earn more than other education levels.
- Data Scientists (about 56K) and Software Engineers (about 52K) have the lowest average pay among the larger groups, while Data Scientists also show high attrition.
- Satisfaction is spread almost evenly across Dissatisfied, Satisfied, Neutral and Very Satisfied, each with about 865 to 890 employees reviewed. Very Dissatisfied is much smaller at 123.
- Average job satisfaction (3.43) and manager rating (3.47) are close to each other and sit just above the middle of the scale.

## ✅ Solutions and Recommendations

| Issue|                                                      | Recommended action |
| Very high attrition in Sales Representatives and Recruiters | Run exit and stay interviews, review targets and workload, and introduce clear career steps and retention incentives |
| High attrition among Data Scientists                        | Benchmark pay against the market and add skill growth and project ownership opportunities |
| Low pay for large technical groups                          | Review salary bands for Data Scientists and Software Engineers against external benchmarks |
| Higher attrition among single employees                     | Offer flexible work and team engagement programs that suit early-career staff |
| Falling headcount in early tenure                           | Strengthen onboarding, assign mentors and hold structured check-ins in the first two years |
| Employees who are dissatisfied or neutral                   | Use regular pulse surveys and act on the feedback by team |
| Manager ratings close to the middle of the scale            | Provide leadership coaching and track manager rating by team |
| Reliance on one location (California)                       | Plan hiring and retention for each state so that risk is not concentrated |

## 🧪 Dashboard Review and Feedback

1. Average performance shows 1.02 on a gauge that runs from 0 to 5. Confirm the rating scale and the measure logic, because the value looks low next to satisfaction scores of about 3.4.
2. Label the gender categories directly on the donut chart so that percentages can be read without the legend.
3. Add a clear label such as Attrition Rate to the table on the Attrition and Retention page. The No, Yes and Total columns are easy to misread.
4. Add a salary comparison by attrition status so that the link between pay and leaving can be tested directly.
5. Add a year or date slicer so that attrition and satisfaction can be viewed over time.
6. Add a note on the sample size when a role has very few people. HR Manager, for example, has only 4 employees, so its average salary should be read with care.
7. Keep text size and colors consistent across pages, and reduce the faded labels on some charts to improve readability.

## 🖼️ Screenshots:

https://github.com/ShivaniSingh33/HR-Analytics/blob/main/Snapshot%20of%20the%20Dashboards.png

## 👤 Author
[Shivani Singh]

[LinkedIn]((http://linkedin.com/in/shivanisingh33))






Shivani Singh
11:15 (18 minutes ago)
to Shivani, me

````markdown
# 👥 HR Attrition and Performance Analysis Dashboard

An interactive Power BI report that helps HR and business leaders understand why employees leave, where pay and performance do not line up, and how satisfaction relates to retention.



![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)




![DAX](https://img.shields.io/badge/DAX-Measures-1428A0?style=for-the-badge)




![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)



---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Business Problem](#-business-problem)
3. [Objectives](#-objectives)
4. [Tech Stack](#-tech-stack)
5. [Data Model](#-data-model)
6. [How the Dashboard Answers the Business Problem](#-how-the-dashboard-answers-the-business-problem)
7. [Measures Used](#-measures-used)
8. [Key Insights](#-key-insights)
9. [Solutions and Recommendations](#-solutions-and-recommendations)
10. [Dashboard Review and Feedback](#-dashboard-review-and-feedback)
11. [Screenshots](#-screenshots)
12. [How to Use](#-how-to-use)
13. [Author](#-author)

---

## 🔎 Overview

This project analyzes a workforce of 1,470 employees across Human Resources, Sales and Technology. The report has five pages: Home, Executive, Attrition and Retention, The Value Matrix, and Performance and Satisfaction. Every page includes slicers for job role, gender, department, marital status, education and years at company, so leaders can filter to any group they care about.

### Headline Figures

| Metric | Value |
|---|---|
| Total employees | 1,470 |
| Active employees | 1,233 |
| Employees who left | 237 |
| Attrition rate | 16.12% |
| Average salary | 112.96K |
| Average job satisfaction | 3.43 |
| Average manager rating | 3.47 |
| Average years at company | 4.56 |

---

## ❓ Business Problem

Losing employees is expensive. Every departure brings recruiting, onboarding and training costs, and a loss of knowledge and team stability. Leadership needs clear answers to questions that raw HR data cannot give quickly:

- How many people are leaving, and is the rate a concern?
- Which job roles, groups and tenure bands lose the most people?
- Is pay fair across roles and education levels, and does it relate to who leaves?
- Are employees satisfied, and do performance and manager ratings show warning signs?
- Where should HR focus limited time and budget first?

---

## 🎯 Objectives

- Give leadership a single view of workforce size, attrition and pay
- Pinpoint the roles and employee groups with the highest attrition
- Compare compensation by role, education level and field of study
- Track performance, job satisfaction and manager ratings over time
- Turn the findings into practical retention actions

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Power BI Desktop | Report design and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures held in a dedicated Measure_Table |
| Data Modeling | Relationships between the employee table and lookup tables |
| .pbix | Report file |

---

## 🗂️ Data Model

The model separates employee records from lookup tables so that filters work across every page.

| Table | Role |
|---|---|
| Employee | Main table with one row per employee |
| DimDate | Date table used for yearly trends |
| EducationLevel | Education lookup |
| PerformanceRating | Performance review records |
| RatingLevel | Rating scale lookup |
| SatisfiedLevel | Satisfaction scale lookup |
| Measure_Table | Holds all DAX measures |

> [Add the source of your dataset here.]

---

## 🧭 How the Dashboard Answers the Business Problem

### Problem 1: How big is the workforce, and how many people have left?
Page: Executive

The overview shows 1,470 total employees, 1,233 active employees and a 16.12% attrition rate next to the 112.96K average salary. Charts break the workforce down by gender, department and by state and department. Technology is the largest department, followed by Sales, with Human Resources the smallest. California holds the largest share of employees.

### Problem 2: Who is leaving?
Page: Attrition and Retention

The page shows 237 leavers and a 16.12% rate. A job role table lists attrition by role, a bar chart splits attrition by marital status, and a line chart shows headcount by years at company. This makes it clear where attrition is concentrated instead of treating it as one company-wide number.

### Problem 3: Is pay fair and competitive?
Page: The Value Matrix

A table lists headcount, average salary and average tenure for every job role. A column chart compares average salary by education level and department, and a treemap shows average salary by job role and education field. Together they show whether pay follows role, education and tenure, and where it does not.

### Problem 4: Are employees satisfied and performing?
Page: Performance and Satisfaction

KPI cards show average job satisfaction, manager rating and tenure. A gauge and a yearly line chart track average performance. A bar chart counts employees reviewed at each satisfaction level, and a scatter chart compares manager rating with job satisfaction by gender. This links the human side of the data to the retention problem.

---

## 📐 Measures Used

| Measure | What it shows |
|---|---|
| Total Employees | Headcount |
| Active Employees | Employees still with the company |
| Attrition Count | Number of employees who left |
| Attrition Rate (%) | Leavers as a share of total employees |
| Average Salary | Mean salary of the selected group |
| Avg Job Satisfaction | Mean job satisfaction score |
| Avg Manager Rating | Mean rating given to managers |
| Avg Performance | Mean performance rating |
| Avg Years at Company | Mean tenure |
| Employees_Reviewed | Employees with a performance review |

> [Add the DAX formulas here if you want to include them.]

---

## 📈 Key Insights

### Attrition is concentrated in a few roles

| Job role | Attrition rate |
|---|---|
| Sales Representative | 39.76% |
| Recruiter | 37.50% |
| Data Scientist | 23.75% |
| Sales Executive | 17.43% |
| Software Engineer | 15.99% |
| HR Executive | 10.71% |
| Machine Learning Engineer | 6.85% |
| Senior Software Engineer | 6.82% |
| Manager | 5.41% |
| Engineering Manager | 2.67% |

The company average is 16.12%, so Sales Representatives and Recruiters lose employees at more than double the average, and Data Scientists lose almost one in four.

### Other findings

- Single employees account for the highest attrition count, followed by married employees. Divorced employees have the lowest.
- Headcount falls with tenure, from around 190 employees at the start to around 100 near year seven, with a slight recovery after that.
- Pay rises with seniority and education. Managers and senior leaders earn several times more than individual contributors, and doctorate and master's holders earn more than other education levels.
- Data Scientists (about 56K) and Software Engineers (about 52K) have the lowest average pay among the larger groups, while Data Scientists also show high attrition.
- Satisfaction is spread almost evenly across Dissatisfied, Satisfied, Neutral and Very Satisfied, each with about 865 to 890 employees reviewed. Very Dissatisfied is much smaller at 123.
- Average job satisfaction (3.43) and manager rating (3.47) are close to each other and sit just above the middle of the scale.

---

## ✅ Solutions and Recommendations

| Issue | Recommended action |
|---|---|
| Very high attrition in Sales Representatives and Recruiters | Run exit and stay interviews, review targets and workload, and introduce clear career steps and retention incentives |
| High attrition among Data Scientists | Benchmark pay against the market and add skill growth and project ownership opportunities |
| Low pay for large technical groups | Review salary bands for Data Scientists and Software Engineers against external benchmarks |
| Higher attrition among single employees | Offer flexible work and team engagement programs that suit early-career staff |
| Falling headcount in early tenure | Strengthen onboarding, assign mentors and hold structured check-ins in the first two years |
| Employees who are dissatisfied or neutral | Use regular pulse surveys and act on the feedback by team |
| Manager ratings close to the middle of the scale | Provide leadership coaching and track manager rating by team |
| Reliance on one location (California) | Plan hiring and retention for each state so that risk is not concentrated |

---

## 🧪 Dashboard Review and Feedback

Notes on how to make the report stronger:

1. Average performance shows 1.02 on a gauge that runs from 0 to 5. Confirm the rating scale and the measure logic, because the value looks low next to satisfaction scores of about 3.4.
2. Label the gender categories directly on the donut chart so that percentages can be read without the legend.
3. Add a clear label such as Attrition Rate to the table on the Attrition and Retention page. The No, Yes and Total columns are easy to misread.
4. Add a salary comparison by attrition status so that the link between pay and leaving can be tested directly.
5. Add a year or date slicer so that attrition and satisfaction can be viewed over time.
6. Add a note on the sample size when a role has very few people. HR Manager, for example, has only 4 employees, so its average salary should be read with care.
7. Keep text size and colors consistent across pages, and reduce the faded labels on some charts to improve readability.

---

## 🖼️ Screenshots

### Executive


![Executive](images/executive.png)



### Attrition and Retention


![Attrition and Retention](images/attrition-retention.png)



### The Value Matrix


![The Value Matrix](images/value-matrix.png)



### Performance and Satisfaction


![Performance and Satisfaction](images/performance-satisfaction.png)



---

## 🚀 How to Use

1. Clone this repository.
2. Open the .pbix file in Power BI Desktop.
3. Use the navigation buttons to move between pages and the slicers to filter by role, gender, department, marital status, education and tenure.

---

## 👤 Author

[Your Name]

[LinkedIn](https://linkedin.com/in/your-profile) | [Portfolio](https://your-portfolio.com) | [Email](mailto:your-email@example.com)
