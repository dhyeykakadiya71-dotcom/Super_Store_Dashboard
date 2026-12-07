# Superstore Sales & Profit Analysis Dashboard

An interactive Power BI dashboard that analyzes Superstore business performance across sales, profit, product categories, quantity, discounts, and cities.

**Author:** Kakadiya Dhyey  |  **Project Type:** Data Analytics / Business Intelligence  |  **Primary Tool:** Microsoft Power BI

---

## Project Overview

This project uses the Superstore sales dataset (9,994 order records) to build a single-page Power BI dashboard. The report is styled with a "Real Canadian Superstore" theme and brings together four headline KPIs, four charts, and slicers so that sales and profit can be explored in one place.

## Project Objective

To analyze Superstore business performance through sales, profit, product categories, quantity, discounts, and city-wise analysis using interactive Power BI visualizations.

## Dashboard Preview

![Superstore Power BI Dashboard](output/superstore-dashboard-output(1).webp)

## Key Performance Indicators

The dashboard has four KPI cards at the top of the page:

| KPI | Displayed Value |
|-----|-----------------|
| Total Sales | $2.3M |
| Average Discount | $1.56K |
| Total Quantity | 38K |
| Total Profit | $286.40K |

## Dashboard Visualizations

| # | Visualization | Chart Type | What It Shows |
|---|---------------|-----------|---------------|
| 1 | Total Sales by Category | Horizontal bar chart | Sales compared across Technology, Furniture, and Office Supplies |
| 2 | Total Quantity by City | Column chart | Product quantity sold in each city |
| 3 | Total Profit by Year and Quarter | Line chart | Profit trend over time (2014 to 2017) |
| 4 | Average Discount by Ship Year | Pie chart | Discount values compared across shipping years |

## Interactive Features

- **Category slicer** to filter the report by product category.
- **City slicer** to filter the report by city.
- **Apply all slicers button** in the top-right corner of the page.

Users can change the slicer selections to explore different sections of the data, and the visuals on the page update accordingly.

## Key Business Insights

These observations are taken directly from the dashboard as displayed:

- **Technology** has the highest sales of the three categories (about $0.84M), followed by Furniture ($0.74M) and Office Supplies ($0.72M).
- **New York City** has the highest total quantity (3.4K), followed by Los Angeles (2.9K) and Philadelphia (2.0K). Quantity drops sharply after the top few cities.
- **Profit trend:** quarterly profit rises and falls through the year, with the highest point (about $38K) appearing in late 2016.
- **Discounts by ship year:** 2017 has the largest share of the pie (33.16%), followed by 2016 (25.38%), 2015 (21.2%), and 2014 (19.77%).

## Tools and Technologies Used

| Tool | Purpose |
|------|---------|
| Microsoft Power BI | Building the report, visuals, slicers, and dashboard layout |
| CSV (`Sample - Superstore.csv`) | Source dataset |

## Repository Structure

```text
Super_Store_Dashboard/
│
├── assets/
│   └── superstore-dashboard-output.webp
│
├── dashboard_canvas/
│   └── Real Canadian Superstore Dashboard Template.png
│
├── Sample - Superstore.csv
├── Superstore_Dashboard.pbix
└── README.md
```

| File / Folder | Description |
|---------------|-------------|
| `Superstore_Dashboard.pbix` | The Power BI report file |
| `Sample - Superstore.csv` | Dataset used in the dashboard |
| `dashboard_canvas/` | Background/template image used for the dashboard design |
| `assets/` | Dashboard screenshot used in this README |

## How to Explore the Project

1. Clone or download the repository:
   ```bash
   git clone https://github.com/dhyeykakadiya71-dotcom/Super_Store_Dashboard.git
   ```
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
3. Open `Superstore_Dashboard.pbix` in Power BI Desktop.
4. Use the category and city slicers, then click **Apply all slicers**, to explore the data.
5. Hover over the charts to see detailed values.

## Project Presentation Video

Watch the full walkthrough of this project here:

**[Project Presentation Video (Google Drive)](https://drive.google.com/file/d/12dbr7EUBRE3B_WE8Ps9MVKzGOzMjlLy7/view?usp=sharing)**

## Author Information

**Kakadiya Dhyey**

Power BI Dashboard Developer | Aspiring Data Analyst

## Contact and Social Profiles

| Platform | Link |
|----------|------|
| GitHub Profile | [dhyeykakadiya71-dotcom](https://github.com/dhyeykakadiya71-dotcom) |
| LinkedIn | [Dhyey Kakadiya](https://www.linkedin.com/in/dhyey-kakadiya-a892a1454) |
| Project Repository | [Super_Store_Dashboard](https://github.com/dhyeykakadiya71-dotcom/Super_Store_Dashboard) |
