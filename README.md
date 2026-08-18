# Power BI Store Data Analysis

A foundational Power BI project focused on data cleaning, transformation, data modeling, and interactive dashboard development.

## Dataset

The project uses two connected source files containing **23 observations**:

* [`store_detail_dataset.csv`](data/raw/store_detail_dataset.csv) — Main store transaction data
* [`code_reference.xlsx`](data/raw/code_reference.xlsx) — Lookup/reference table

The dataset is relatively small and is intended primarily for practicing fundamental Power BI and data analytics concepts.

## What Was Done

* Loaded and connected both source files in Power BI
* Cleaned and transformed the data using Power Query
* Removed data inconsistencies and corrected data types
* Created relationships between the datasets
* Exported the cleaned dataset as [`cleaned_store_dataset.xlsx`](data/cleaned/cleaned_store_dataset.xlsx)
* Built an interactive Power BI dashboard

### Dashboard Features

* **Sales by Ship Mode** — Pie chart showing sales distribution across shipping methods
* **Sales by Region** — Bar chart comparing sales across regions
* **Store Locations by State** — Map visualization showing store locations
* **Order Count** — KPI displaying the total number of orders
* **Customer Count** — KPI displaying the number of customers

## Dashboard Preview

![Power BI Dashboard](reports/dashboard_preview.png)

## Data Model

![Power BI Data Model](reports/data_model.png)

## Project Files

### Raw Data

* [`store_detail_dataset.csv`](data/raw/store_detail_dataset.csv)
* [`code_reference.xlsx`](data/raw/code_reference.xlsx)

### Cleaned Data

* [`cleaned_store_dataset.xlsx`](data/cleaned/cleaned_store_dataset.xlsx)

### Reports

* [`Dashboard Preview`](reports/dashboard_preview.png)
* [`Data Model`](reports/data_model.png)

## Folder Structure

```text
powerbi-store-analysis/
├── data/
│   ├── raw/
│   │   ├── store_detail_dataset.csv
│   │   └── code_reference.xlsx
│   └── cleaned/
│       └── cleaned_store_dataset.xlsx
├── reports/
│   ├── dashboard_preview.png
│   └── data_model.png
└── README.md
```

## Skills Demonstrated

* Power BI
* Power Query
* Data Cleaning
* Data Transformation
* Data Modeling
* Data Visualization
* KPI Development
* Working with CSV and Excel datasets

## Future Improvements

* Add more advanced DAX measures
* Add interactive slicers and filters
* Expand the dataset for more detailed analysis
* Add additional business-focused visualizations
* Develop more advanced dashboards as Power BI skills progress
