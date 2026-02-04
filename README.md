# Sales Performance Dashboard (Power BI)

## Overview

This project presents an interactive **Sales Performance Dashboard** built using Power BI to analyze retail sales data and communicate business insights effectively.

The dashboard focuses on tracking key performance indicators (KPIs), identifying high- and low-performing regions and products, analyzing sales trends over time, and understanding the impact of discounts on profitability.

This project is designed to demonstrate **data modeling, DAX, visualization, and business storytelling skills** using Power BI.

---

## Dataset

The dataset contains transactional sales records from a retail superstore.
Each row represents an individual order and includes information such as:

* Order and shipping dates
* Customer segment and region
* Product category and sub-category
* Sales amount, profit, discount, and quantity

The data was cleaned and validated in Excel before being loaded into Power BI.

---

## Tools & Technologies

* **Power BI Desktop** – data modeling, DAX, and dashboard creation
* **DAX** – creation of dynamic measures and KPIs
* **Excel** – initial data cleaning and preparation

---

## Project Structure

```
PowerBI-Sales-Dashboard/
├── data/
│   └── cleaned_data.xlsx
├── Sales_Dashboard.pbix
└── README.md
```

---

## Data Model

* Single-table (flat) data model
* No external relationships
* Optimized for clarity and performance

This structure is appropriate for exploratory and reporting-focused dashboards.

---

## Key Measures (DAX)

The following core measures were created to support analysis:

* **Total Sales**
* **Total Profit**
* **Total Orders**
* **Profit Margin**

These measures dynamically update based on slicer selections and filter context.

---

## Dashboard Features

### KPI Section

* Total Sales
* Total Profit
* Total Orders
* Profit Margin

Provides a quick, high-level view of overall business performance.

---

### Interactive Filters (Slicers)

* Region
* Category
* Segment
* Year (derived from Order Date hierarchy)

These slicers allow users to explore the data across multiple business dimensions.

---

### Core Visuals

* **Sales and Profit by Region** – comparison of regional performance
* **Sales and Profit by Category** – evaluation of product category contribution
* **Monthly Sales Trend** – time-based analysis to identify trends and seasonality

---

### Advanced Analysis

* **Discount vs Profit (Scatter Plot)**

  * Analyzes the relationship between discount levels and profitability at the transaction level
* **Top 10 Sub-Categories by Profit**

  * Identifies the most profitable product sub-categories using Top N filtering

---

## Key Insights

* Higher discount levels are frequently associated with reduced or negative profitability
* A small number of product sub-categories contribute disproportionately to total profit
* Some regions generate strong sales but comparatively lower margins
* Sales show consistent growth with visible seasonal variation

---

## Business Recommendations

* Review discount strategies to protect profit margins
* Focus growth efforts on high-performing product sub-categories
* Reassess loss-making products and pricing strategies
* Prioritize regions with strong profitability rather than just high sales volume

---

## Notes

This project emphasizes **clarity, insight generation, and decision support** rather than complex modeling or advanced visuals.
It reflects how Power BI is commonly used in real business environments for reporting and analysis.

---

## Why This Project

This dashboard demonstrates the ability to:

* Translate raw data into actionable insights
* Design clean and intuitive dashboards
* Use DAX for dynamic calculations
* Communicate analysis clearly to non-technical stakeholders