# Bank Customer Churn Analysis

## Project Overview
This project analyzes a bank's customer dataset (`10,000` records) to identify key drivers of customer churn and visualize actionable insights using an interactive **Power BI** dashboard.

## Key Metrics (KPIs)
- **Total Customers:** 10,000
- **Churned Customers:** 2,037
- **Churn Rate:** 20.37% (`DIVIDE(SUM(Churn_Modelling[Exited]), COUNTROWS(Churn_Modelling), 0)`)
- **Average Balance:** $76,485.89

## Dashboard Highlights
![Bank Customer Churn Dashboard](dashboard.png)

- **KPI Cards:** Total Customers, Churned Customers, Churn Rate (%), and Average Balance.
- **Churn Rate by Geography:** Clustered Column Chart comparing France, Germany, and Spain.
- **Churn by Gender:** Donut Chart displaying the proportion of churned male vs. female customers.
- **Churn Rate by Number of Products:** Clustered Column Chart showing churn impact across product counts.
- **Active vs. Inactive Members:** Bar Chart comparing churned customers by activity status.
- **Interactive Slicers:** Filter the entire dashboard by `Geography` and `Gender`.

## Files Included
- `Bank_Churn_Dashboard.pbix` — Interactive Power BI Desktop file.
- `dashboard.png` — Final dashboard screenshot.
- `Churn_Modelling.csv` / `Churn_Cleaned.csv` — Dataset used for the analysis.
- `Bank_Churn_Documentation.pdf` — Complete project documentation.
