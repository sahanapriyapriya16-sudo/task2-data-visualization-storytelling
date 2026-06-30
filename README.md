# Task 2: Data Visualization and Storytelling

**Internship:** Data Analyst Internship — Elevate Labs
**Objective:** Create visualizations that convey a compelling business story from sales data.

## What's in this repo
- `Superstore.csv` — sales dataset (2,000 orders, 2023–2024) covering Region, Segment, Category, Sub-Category, Sales, Quantity, Discount, and Profit.
- `charts/` — individual chart images used in the report.
- `Sales_Visual_Story_Report.pdf` — the final visual report with narrative, takeaways, and an executive summary slide.
- `make_data.py`, `make_charts.py`, `build_report.py` — scripts used to generate the dataset, charts, and report.

## Approach
1. **Chart selection matched to data type:** line chart for trend over time, bar charts for categorical comparison, scatter plot for the relationship between discount and profit, donut chart only where there were just 3 segments to compare.
2. **Avoided clutter:** a limited, consistent color palette (navy/gold/gray) was used throughout, with color reserved for highlighting the most important bars/segments rather than decorating every element.
3. **Insight-first narrative:** each chart is paired with a short explanation of *why* that chart type was chosen and a one-line business takeaway, rather than presenting charts with no interpretation.
4. **Executive summary table:** a single-page storyboard at the end ties all six charts into one set of insights and recommended actions, so a non-technical stakeholder can read just that page and get the full picture.

## Key Findings
- Sales trend upward across 2023–2024 with visible seasonal peaks.
- The West region leads in sales, but all four regions are reasonably balanced.
- Furniture generates strong revenue but the weakest profit of the three categories.
- Profit turns negative once discount rates climb above roughly 20–30%, which explains most of Furniture's underperformance.
- A small number of sub-categories account for a disproportionate share of total sales.
- The Consumer segment drives about half of all sales.

## Tools Used
Python (pandas, matplotlib) for data generation and chart creation, and ReportLab for assembling the final PDF report. (Tableau/Power BI were the suggested tools in the brief; Python was used here as a free, scriptable alternative that produces the same visual report deliverable.)

---

