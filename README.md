# Electronics Sales and Dispatch Analysis

## Project Overview

This project analyses electronic product sales and dispatch data to explore sales performance, customer demand, revenue distribution, and delivery time.

I built it during my internship at AICIC Concepts, using a dataset of approximately 50,000 records. I started with an Excel dashboard as a first pass, then rebuilt and extended the analysis in Power BI with interactive slicers and year-over-year trends.

## Key Findings

- **Total revenue:** The business generated approximately ₦28 billion in revenue across roughly 50,000 records.
- **Top region by revenue:** The West region generated the highest revenue at ₦5.9 billion, accounting for about 21% of total revenue.
- **Top brand by revenue:** Google generated the highest brand revenue at ₦1.51 billion, approximately 5% of total revenue.
- **Units sold:** A total of 275,689 units were sold.
- **Dispatch time:** Average dispatch time was 30.59 days.
- **Time period:** The dataset covers sales from 2023 to 2025. Note that 2023 and 2025 contain partial-year data, so yearly revenue comparisons should be interpreted with this in mind.

## Project Objectives

- Analyse revenue generated across different regions.
- Examine sales performance across product brands.
- Understand the number of units sold.
- Explore average dispatch time.
- Compare sales trends across years.
- Present findings through interactive dashboards.

## Dataset

- **Name:** Capstone Project
- **Format:** CSV
- **Records:** Approximately 50,000
- **Main fields:** Product, brand, region, order and dispatch dates, units sold, and revenue.

## Tools Used

- **Microsoft Excel:** Data organisation, PivotTables, charts, and dashboard creation.
- **Microsoft Power BI:** Data visualisation, interactive dashboards, and slicers.
- **DAX:** Calculated dispatch days.

## Excel Dashboard

The Excel dashboard was my first pass at exploring the dataset. It uses PivotTables, charts, and slicers.

**Features:**

- Revenue by region.
- Sales by brand.
- Units sold.
- Average dispatch time.
- Interactive filtering.

![Excel Dashboard](Screenshot%202026-12-05%20Excel.png)

[Watch the Excel dashboard walkthrough](https://drive.google.com/file/d/1B84zAQMGbl2LWpAXkcSlJ_j7NjOt5yWM/view?usp=drivesdk)

## Power BI Dashboard

I rebuilt the analysis in Power BI and extended it with a yearly trend view and a Top 7 brands analysis, which are not in the Excel version.

**Features:**

- Revenue by region.
- Revenue by brand.
- Units sold.
- Average dispatch time.
- Sales trends across years.
- Top 7 brands analysis.
- Interactive slicers.

**Dispatch days calculation (DAX):**

```DAX
Dispatch Days = DATEDIFF('Sales'[Order Date], 'Sales'[Dispatch Date], DAY)
```

![Power BI Dashboard](Screenshot%202026-12-05%20PowerBI.png)

[Watch the Power BI dashboard walkthrough](https://drive.google.com/file/d/1AvpUtPkWhTtzUN2nWnCucjsKwtfYt_D6/view?usp=drivesdk)

## What I Learned

- Organising and analysing large datasets.
- Building PivotTables and charts in Excel.
- Creating interactive dashboards and using slicers in Power BI.
- Writing basic DAX calculations.
- Choosing visuals that communicate clearly.
- Presenting data accurately and avoiding misleading comparisons.

## Conclusion

Building the same analysis in two tools showed me what each does well: Excel for quick exploration and Power BI for interactive dashboards and visual reporting.

This project is part of my learning journey in data analytics, and I plan to keep building practical projects and improving my skills.

**Tools:** Microsoft Excel | Power BI | DAX
