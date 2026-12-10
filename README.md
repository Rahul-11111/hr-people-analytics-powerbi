# HR People Analytics & Attrition Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20(.pbip)-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20KPIs-A855F7?style=for-the-badge)
![Theme](https://img.shields.io/badge/Theme-Cyber%20Violet%20Dark-1A1330?style=for-the-badge)

A dark-mode, purple-themed **Power BI People Analytics & Employee Attrition Dashboard** built using the **Power BI Project (`.pbip`)** format for clean Git version control.

---

## Repository Structure

```text
├── HR_People_Analytics_Dashboard/
│   ├── HR_People_Analytics.pbip              # Main Power BI Project entry file
│   ├── HR_People_Analytics.SemanticModel/    # TMDL data model, DAX measures & Power Query M script
│   └── HR_People_Analytics.Report/           # PBIR report pages, visuals & theme bindings
├── data/
│   └── HR_Employee_Attrition.csv               # 1,470-row IBM HR Analytics schema dataset
├── theme/
│   └── Cyber_Violet_Dark_Theme.json          # Custom Power BI Dark Mode Purple JSON theme
├── screenshots/
│   └── dashboard_preview.png                 # Dashboard UI preview
├── .gitignore                                # Ignores local Power BI cache & temp files
└── README.md                                 # Project documentation
```

---

## Key KPIs & DAX Measures

| Measure | DAX Formula | Description |
| :--- | :--- | :--- |
| **Total Employees** | `COUNTROWS('HR_Employee_Attrition')` | Total workforce headcount (`1,470`) |
| **Attrited Employees** | `CALCULATE([Total Employees], 'HR_Employee_Attrition'[Attrition] = "Yes")` | Count of employees who left |
| **Active Employees** | `CALCULATE([Total Employees], 'HR_Employee_Attrition'[Attrition] = "No")` | Count of retained employees |
| **Attrition Rate %** | `DIVIDE([Attrited Employees], [Total Employees], 0)` | Percentage of workforce attrition |
| **Retention Rate %** | `1 - [Attrition Rate %]` | Overall employee retention rate |
| **Avg Monthly Income** | `AVERAGE('HR_Employee_Attrition'[MonthlyIncome])` | Mean monthly compensation (`$`) |
| **Avg Job Satisfaction** | `AVERAGE('HR_Employee_Attrition'[JobSatisfaction])` | Mean satisfaction score (`1–4` scale) |
| **Avg Years at Company** | `AVERAGE('HR_Employee_Attrition'[YearsAtCompany])` | Average employee tenure in years |

---

## How to Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/hr-people-analytics-powerbi.git
   ```
2. Open **`HR_People_Analytics_Dashboard/HR_People_Analytics.pbip`** in **Power BI Desktop**.
3. Go to **Home → Transform data → Data source settings**, update the CSV path to `data/HR_Employee_Attrition.csv` in your local clone folder, and click **Close & Apply**.
4. Click **Refresh** on the **Home** ribbon to populate all visuals.
