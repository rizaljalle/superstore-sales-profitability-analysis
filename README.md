# Superstore Sales & Profitability Analysis

## Project Overview

This project analyzes sales performance and profitability using the Superstore dataset.

The analysis was conducted using Microsoft Excel and Power Query to clean, explore, and analyze transactional sales data, with a focus on regional performance, sub-category profitability, discount patterns, and profit margins.

The objective is to demonstrate an end-to-end data analysis workflow, from raw data preparation to business-oriented insights and dashboard development.

## Business Questions

This analysis aims to answer:

* Which regions generate the highest sales and profit?
* Which regions have the strongest and weakest profit margins?
* Which product sub-categories contribute positively or negatively to profitability?
* How do discount levels differ across regions and sub-categories?
* Which sub-categories show negative profitability?
* Which areas may require further investigation from a business perspective?

## Dataset

The dataset contains transactional sales information, including:

* Order and shipping information
* Customer information
* Geographic information
* Product categories and sub-categories
* Sales
* Quantity
* Discount
* Profit

## Data Preparation

The data was prepared using Power Query and Microsoft Excel.

Key data preparation steps included:

* Reviewing the dataset structure and data quality
* Standardizing region values
* Checking missing values in Customer ID and Discount
* Validating Order Date and Ship Date formats
* Checking unusual Quantity values
* Removing duplicate records
* Loading the cleaned dataset into Excel for further analysis

## Exploratory Data Analysis

The analysis includes:

* Overall sales and profitability analysis
* Regional sales comparison
* Regional profit comparison
* Regional profit margin analysis
* Sub-category sales and profit analysis
* Discount analysis
* Regional and sub-category profitability comparison

## Key KPIs

| KPI                   |       Result |
| --------------------- | -----------: |
| Total Sales           | 2,297,200.86 |
| Total Profit          |   286,397.02 |
| Overall Profit Margin |          12% |
| Total Orders          |        5,011 |
| Total Customers       |          793 |

## Key Findings

Several findings were identified from the analysis:

* **West** generated the highest sales at approximately **725K** and also achieved the highest regional profit margin at approximately **15%**.
* **Central** generated approximately **501K in sales** but had the lowest regional profit margin at approximately **8%**.
* **East** generated approximately **679K in sales** with a profit margin of approximately **13%**.
* **South** generated approximately **392K in sales** with a profit margin of approximately **12%**.
* Several sub-categories generated negative profitability in specific regions.
* **Tables** showed particularly weak profitability in Central, East, and South.
* Higher discount levels were observed in several low-profit or loss-making sub-categories, suggesting that discount strategy may be an area worth investigating further.
* Profitability varied substantially between regions even for the same sub-category, indicating that regional performance should not be evaluated based on sales alone.

## Business Insights

The analysis suggests several areas that could be investigated further:

1. Review high-discount transactions associated with low or negative profit margins.
2. Investigate underperforming sub-categories, particularly where losses occur despite significant sales.
3. Compare regional pricing and discount strategies.
4. Evaluate product mix and profitability differences between regions.
5. Monitor profit margin alongside sales when evaluating regional performance.

## Dashboard

The project includes an Excel dashboard summarizing key sales and profitability metrics, regional performance, sub-category performance, discount patterns, and profitability insights.

A PDF version of the dashboard is also provided in this repository.

## Tools & Skills

**Tools**

* Microsoft Excel
* Power Query
* Pivot Tables
* Excel formulas
* Data visualization

**Analytical Skills**

* Data Cleaning
* Exploratory Data Analysis
* KPI Analysis
* Profitability Analysis
* Regional Performance Analysis
* Data Visualization
* Business Insight Generation

## Project Structure

```text
superstore-sales-profitability-analysis/
│
├── README.md
├── Superstore_Sales_Profitability_Analysis.xlsx
└── Superstore_Sales_Profitability_Dashboard.pdf
```

## Deliverables

**Excel Workbook**

Contains the complete analysis workflow, including:

* Raw Data
* Cleaning Data
* EDA
* KPI Summary
* Dashboard

**Dashboard PDF**

A presentation-ready version of the final Excel dashboard.

## Note

This project uses the Superstore dataset for portfolio and analytical practice purposes. The findings are intended to demonstrate the analytical process and should not be interpreted as actual company performance.
