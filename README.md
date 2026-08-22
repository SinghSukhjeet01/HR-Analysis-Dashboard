# HR Analysis Dashboard

An interactive Power BI dashboard built to give HR stakeholders a clear, at-a-glance view of workforce dynamics — active headcount, hiring, and attrition, broken down by year, age group, pay type, and region.

## Overview

The report is a single-page dashboard designed for quick reads and drill-down analysis. It combines summary KPI cards with comparative bar charts so HR teams can move from "what's the current headcount" to "where is attrition concentrated" without leaving the page.

## Dashboard Contents

**Filters**
- Year slicer — filters the entire page to a selected reporting year

**KPI Cards**
- Active Employees — current headcount
- New Hires — employees onboarded in the selected period
- Employee Separations — employees who left in the selected period

**Visualizations**
- **Actives by Age Group and Pay Type** — bar chart showing how the active workforce is distributed across age brackets and pay type, useful for spotting generational or compensation-structure imbalances
- **Separations by Region & Age Group** — bar chart breaking down attrition by region and age group, useful for identifying whether turnover is concentrated in specific locations or demographics
- Supporting clustered column and line visuals for trend context across the reporting period

## Tech Stack

- **Tool:** Power BI Desktop
- **Concepts used:** DAX measures, data modeling, slicers/cross-filtering, KPI cards, clustered column and bar charts, line charts for trend analysis

## Getting Started

1. Open `HR.pbix` in Power BI Desktop.
2. If prompted, point the data source connections to your own HR dataset (employee records with fields for status, hire date, separation date, age group, pay type, and region).
3. Use the Year slicer at the top of the report to filter all visuals to a specific reporting period.

## File Structure

```
HR.pbix       -- Power BI report: data model, DAX measures, and single-page dashboard
README.md
```

## Notes

- The dashboard is intentionally kept to a single page to act as an HR "cockpit view" — a fast summary rather than a multi-page deep-dive report.
- Field names and categories (age group, pay type, region) are designed to generalize across most HR datasets with minimal remapping.
