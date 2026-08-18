# Power BI Store Data Analysis

A foundational Power BI data analysis project focused on **data cleaning, transformation, data modeling, and interactive dashboard development**.

## 📊 Project Overview

This project demonstrates the fundamentals of working with Power BI using a small store dataset. The workflow covers importing data from multiple sources, cleaning and transforming the data using Power Query, establishing relationships between datasets, and creating an interactive dashboard to present key metrics.

**Project Level:** Foundational

> **Note:** The dataset contains a small number of observations and is intended primarily for practicing fundamental data analytics and Power BI concepts rather than large-scale business analysis.

## 📁 Dataset

The project uses two source files:

* `store_detail_dataset.csv` — Main store transaction dataset
* `code_reference.xlsx` — Reference/lookup table used to support the data model

The datasets contain **23 observations** and were used to practice data preparation and modeling.

## 🛠️ Tools & Technologies

* **Microsoft Power BI**
* **Power Query** — Data cleaning and transformation
* **Microsoft Excel** — Reference data and cleaned dataset
* **CSV** — Raw transaction data

## 🔄 Data Preparation

The following steps were performed:

1. Imported the CSV and Excel source files into Power BI.
2. Connected the datasets using the appropriate reference fields.
3. Cleaned and transformed the data using Power Query.
4. Removed inconsistencies and corrected data types.
5. Created relationships within the data model.
6. Exported the cleaned dataset as `cleaned_store_dataset.xlsx`.
7. Built an interactive dashboard to visualize the results.

## 📈 Dashboard

The dashboard includes the following visualizations and key performance indicators:

* **Sales by Ship Mode** — Pie chart showing the distribution of sales across different shipping methods.
* **Sales by Region** — Bar chart comparing sales across geographical regions.
* **Store Locations by State** — Map visualization showing store distribution.
* **Order Count** — KPI displaying the total number of orders.
* **Customer Count** — KPI displaying the number of customers.

### Dashboard Preview

![Power BI Dashboard](reports/dashboard_preview.png)

## 🗂️ Data Model

The project uses a connected data model consisting of the main store dataset and a reference table.

![Data Model](reports/data_model.png)

## 📂 Project Structure

```text
powerbi-store-analysis/
│
├── data/
│   ├── raw/
│   │   ├── store_detail_dataset.csv
│   │   └── code_reference.xlsx
│   │
│   └── cleaned/
│       └── cleaned_store_dataset.xlsx
│
├── reports/
│   ├── dashboard_preview.png
│   └── data_model.png
│
└── README.md
```

## 🎯 Key Learning Outcomes

This project provided practical experience with:

* Importing data from multiple file formats
* Cleaning and transforming data using Power Query
* Working with relationships between datasets
* Creating a basic data model
* Building Power BI visualizations
* Using KPIs to present important metrics
* Organizing a data analytics project for GitHub

## 🚀 Future Improvements

As my Power BI skills develop, this project could be expanded by:

* Adding more advanced DAX measures
* Creating additional sales and customer analysis
* Adding interactive filters and slicers
* Expanding the dataset for more meaningful analysis
* Developing additional dashboards for deeper business insights
