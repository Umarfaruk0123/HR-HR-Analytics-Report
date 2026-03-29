# 👥 HR Analytics Dashboard — Workforce Insights | Power BI Project

A complete HR analytics project for **Employee Workforce Data** built using **Microsoft Power BI** and **Excel**. The project involves cleaning employee records, building data models, writing DAX measures, and designing an interactive dashboard to help HR teams make data-driven decisions around salaries, attrition, and workforce demographics.

---

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoftpowerbi&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-6B4FBB?style=for-the-badge&logo=microsoftpowerbi&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📁 Project Structure

```
HR-Analytics-Dashboard/
│
├── HR_Analytics_Dataset.xlsx                          # Employee dataset (500 records)
├── HR_Analytics_Dashboard___Workforce_Insights.pbix  # Power BI dashboard file
└── README.md                                         # Project documentation
```

---

## 📊 Dataset Overview

The dataset contains **500 employee records** with **14 columns** including:

| Column | Description |
|--------|-------------|
| Emp ID | Unique employee identifier |
| Employee Name | Employee full name |
| Gender | Male / Female / Non-Binary |
| Age | Employee age in years |
| Department | Engineering / HR / Finance / Sales / IT / Legal / Marketing / Operations |
| Job Title (Indian Context) | Designation within the department |
| Education Qualification | Highest degree (B.Tech, MBA, MCA, B.Com, etc.) |
| Date of Join | Date the employee joined the organization |
| Salary | Monthly salary in INR |
| Leave Balance | Remaining leave days available |
| Status | Active / Resigned / On Leave |
| City | Employee base city |
| Performance Rating | Rating on a scale of 2.5–5.0 |
| Years of Experience | Total professional experience in years |

---

## 📈 Dashboard Visuals

The dashboard includes **8 interactive visuals** on a single-page layout:

| Visual | Description |
|--------|-------------|
| **KPI Card — Total Salary Budget** | Total monthly salary expenditure across all employees |
| **KPI Card — Total Leave Balance** | Aggregate leave balance remaining in the organization |
| **Pie Chart** | Salary distribution breakdown by gender |
| **Clustered Column Chart** | Salary comparison across departments and job roles |
| **Donut Chart** | Employee status distribution (Active / Resigned / On Leave) |
| **Scatter Chart** | Age vs salary correlation segmented by department |
| **100% Stacked Column Chart** | Education qualification distribution across the workforce |
| **Clustered Column Chart** | Employee headcount and status trend by year of joining |

---

## 🔍 Key Insights

- 💰 **Engineering and IT** departments account for the largest share of the total salary budget
- 🎓 Employees with **MBA qualifications** command a significantly higher average salary
- 📈 **Age and Salary** show a strong positive correlation, especially in Finance and Legal
- ⚠️ Around **15% of employees** carry a "Resigned" status — a key attrition signal for HR
- 🏙️ **Mumbai, Bangalore, and Delhi** have the highest employee concentration
- 👩 **HR and Marketing** departments show higher female representation than Engineering

---

## 🛠️ Tools & Features Used

- **Microsoft Power BI Desktop**
- **Microsoft Excel** — Data source & preparation
- **DAX (Data Analysis Expressions)** — Salary KPIs, leave aggregations, custom measures
- **Power Query (M Language)** — Data cleaning, column transformation & date hierarchies
- **Data Modeling** — Relationship mapping for multi-dimensional analysis
- KPI Cards, Pie, Donut, Scatter, Stacked Column Charts & Slicers
- Interactive Dashboard with Department-level cross-filtering

---

## 🚀 How to Use

1. Download both files (`HR_Analytics_Dataset.xlsx` and the `.pbix` file)
2. Open `HR_Analytics_Dashboard___Workforce_Insights.pbix` in Power BI Desktop
3. If prompted, update the data source path to point to `HR_Analytics_Dataset.xlsx`
4. Click **Refresh** to load the data
5. Use the **Department slicer** to filter all visuals simultaneously
6. Hover over the **Scatter Chart** to explore individual employee-level details

---

## 👤 Author

> **[Your Name]**
>
> 🔗 [LinkedIn](https://www.linkedin.com/in/umarfaruk-shaikh/) | 🐙 [GitHub](https://github.com/Umarfaruk0123)

---

⭐ If you found this project helpful, give it a star!

