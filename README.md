# 📊 HR Analytics Dashboard — Power BI

> An interactive HR Analytics Dashboard built in Power BI to help HR teams monitor workforce trends, track employee attrition, and make data-driven decisions.

---

## 📸 Dashboard Preview

> Open `HR_Analytics_Dashboard.pbix` in Power BI Desktop to interact with the live report.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Metrics](#key-metrics)
- [Visuals & Charts](#visuals--charts)
- [Data Model](#data-model)
- [DAX Measures](#dax-measures)
- [Getting Started](#getting-started)
- [Folder Structure](#folder-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The HR Analytics Dashboard provides a single-page, executive-level view of an organization's workforce. It enables HR managers and business leaders to:

- Monitor overall headcount and active employee counts
- Track attrition trends across departments, age groups, education, and gender
- Understand job satisfaction distribution by role
- Filter data dynamically by education level

---

## Key Metrics

| KPI | Description |
|-----|-------------|
| **Overall Employees** | Total employee count in the dataset |
| **Attrition** | Total number of employees who left |
| **Attrition Rate** | Attrition Count ÷ Total Employees (%) |
| **Active Employees** | Employees currently active (Total − Attrition) |
| **Average Age** | Average age of all employees |

---

## Visuals & Charts

### 1. Department-wise Attrition *(Pie Chart)*
Shows the share of attrition split across departments (e.g., HR, R&D, Sales), helping identify which department has the highest turnover.

### 2. Employees by Age Group & Gender *(Clustered Column Chart)*
Breaks down the headcount by age band (Under 25, 25–34, 35–44, 45–54, Above 55) and gender, revealing demographic distribution.

### 3. Job Satisfaction Rating *(Pivot / Matrix Table)*
Cross-tabulates Job Role against Job Satisfaction levels (1–4), showing how satisfaction is distributed across different roles.

### 4. Education Field-wise Attrition *(Bar Chart)*
Ranks attrition counts by education background (e.g., Life Sciences, Medical, Marketing), identifying which fields have the highest churn.

### 5. Attrition Rate by Gender for Different Age Groups *(Donut Charts)*
Five donut charts — one per age band — each showing male vs. female attrition split within that group.

### 6. Education Slicer
A filter allowing users to slice all visuals by education level (Associates Degree, Bachelor's, Doctoral, High School, Master's Degree).

---

## Data Model

The dashboard is powered by a single flat table sourced from **HR Data.xlsx**.

### Table: `HR Data`

| Column | Type | Description |
|--------|------|-------------|
| `Employee Count` | Numeric | Count of employees (typically 1 per row) |
| `Attrition Count` | Numeric | 1 if employee left, 0 otherwise |
| `Age` | Numeric | Employee age |
| `Gender` | Text | Male / Female |
| `Department` | Text | HR / R&D / Sales |
| `Education` | Text | Highest qualification level |
| `Education Field` | Text | Field of study |
| `Job Role` | Text | Employee's job title |
| `Job Satisfaction` | Numeric (1–4) | Self-reported satisfaction score |
| `CF_age band` | Text | Calculated age group bucket |

> **Note:** `CF_age band` is a calculated column grouping employees into: Under 25, 25–34, 35–44, 45–54, Above 55.

---

## DAX Measures

```dax
-- Total number of employees
Employee Count = SUM('HR Data'[Employee Count])

-- Total attrition (employees who left)
Attrition Count = SUM('HR Data'[Attrition Count])

-- Attrition rate as a percentage
Attrition Rate =
    DIVIDE(
        [Attrition Count],
        [Employee Count],
        0
    )

-- Employees currently active
Active Employees = [Employee Count] - [Attrition Count]

-- Average employee age
Average Age = AVERAGE('HR Data'[Age])
```

> **Calculated Column — Age Band:**
```dax
CF_age band =
    SWITCH(
        TRUE(),
        'HR Data'[Age] < 25, "Under 25",
        'HR Data'[Age] <= 34, "25 - 34",
        'HR Data'[Age] <= 44, "35 - 44",
        'HR Data'[Age] <= 54, "45 - 54",
        "Above 55"
    )
```

---

## Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free) — version 2023.04 or later recommended
- The source data file: `HR Data.xlsx`

### Steps

1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/hr-analytics-dashboard.git
   cd hr-analytics-dashboard
   ```

2. **Open the report**
   - Launch Power BI Desktop
   - Open `HR_Analytics_Dashboard.pbix`

3. **Reconnect the data source** *(if prompted)*
   - Go to **Home → Transform Data → Data Source Settings**
   - Update the file path to point to `data/HR Data.xlsx`
   - Click **Close & Apply**

4. **Refresh the data**
   - Click **Home → Refresh** to load the latest data

---

## Folder Structure

```
hr-analytics-dashboard/
│
├── HR_Analytics_Dashboard.pbix   # Main Power BI report file
├── data/
│   └── HR Data.xlsx              # Source data (HR dataset)
├── docs/
│   └── dashboard overview.jpeg     # Screenshot of the dashboard
└── README.md                     # Project documentation (this file)
```