# Financial Sales Performance Dashboard | Power BI

## Project Overview

The **Financial Sales Performance Dashboard** is an interactive Power BI project designed to monitor and analyze sales performance by comparing actual sales against predefined sales targets.

The report provides insights into overall sales achievement, target progress, salesperson performance, and team-wise performance. It helps users identify performance gaps and understand how actual sales compare with expected targets.

## Objectives

- Compare actual sales with target sales.
- Monitor overall sales performance using key performance indicators (KPIs).
- Analyze individual salesperson performance.
- Evaluate team-wise sales performance.
- Identify differences between actual sales and target sales.
- Track sales performance over time.

## Data Model

The project uses the following tables:

| Table | Purpose |
|---|---|
| dimPeople | Contains salesperson-related information, including salesperson names, teams, and pictures. |
| Actual | Contains actual sales data and date information. |
| Targets | Contains sales target information. |
| Calendar | Supports date-based analysis. |
| Dax measure | Contains the DAX measures used in the report. |

## Key Performance Indicators (KPIs)

The dashboard includes the following measures:

- **Total Actual Sales:** Displays the total sales achieved.
- **Total Salesperson:** Shows the total number of salespeople.
- **Total Target Sales:** Displays the overall sales target.
- **Variance:** Shows the difference between actual sales and target sales.
- **Variance %:** Represents the percentage difference between actual and target sales.

## Dashboard Features

### 1. Actual vs Target Sales Tracking
A KPI visual compares total actual sales against total target sales to monitor progress towards the sales goal.

### 2. Salesperson Performance Analysis
A detailed table displays salesperson information, team details, actual sales, target sales, and sales variance.

### 3. Team-wise Analysis
A team slicer allows users to filter the report and examine performance for individual teams.

### 4. Performance Trend Analysis
Sparklines provide a visual representation of sales variance trends over time.

### 5. Dynamic Performance Insights
The report includes dynamic text that communicates whether actual sales have exceeded, achieved, or fallen short of the target.

## Tools & Technologies

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Data Modeling
- KPI Visualization
- Interactive Slicers
- Tables and Sparklines

## Key Learnings

Through this project, I gained practical experience in:

- Working with multiple tables in Power BI.
- Organizing data using a dimensional data model.
- Creating DAX measures for sales performance analysis.
- Building KPI visuals to compare actual and target values.
- Using slicers for interactive report filtering.
- Presenting salesperson and team-level performance insights.
- Creating dynamic performance summaries.

## Project File

The Power BI report is available in this repository as a `.pbix` file.

**File:** `financial.pbix`

---

**Project Type:** Data Analytics | Financial Reporting | Business Intelligence

**Tool:** Microsoft Power BI
