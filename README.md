# Power BI Store Data Analysis

A beginner friendly, hands on project exploring basic data cleaning and dashboard building in Power BI.

## Dataset
- 23 observations across 2 connected source files
- `store_detail_dataset.csv` — main store transactions
- `code_reference.xlsx` — lookup/reference table

## What Was Done
- Loaded and connected both source files in Power BI
- Cleaned and transformed data using Power Query (removed inconsistencies, fixed data types)
- Exported cleaned data as `cleaned_store_dataset.xlsx`
- Built an interactive dashboard with:
  - Sales breakdown by Ship Mode (pie chart)
  - Sales by Region (bar chart)
  - Store locations by State (map)
  - Order Count and Customer Count KPIs

## Dashboard Preview
![Dashboard](reports/dashboard_preview.png)

## Data Model
![Data Model](reports/data_model.png)

## Folder Structure
powerbi-store-analysis/
├── data/
│   ├── raw/                  
│   └── cleaned/              
└── reports/
