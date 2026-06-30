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

## Interview Questions — Answers

**1. What is the importance of data visualization?**
It turns raw numbers into patterns a human can actually absorb quickly. Visualization speeds up decision-making, surfaces trends and outliers that are easy to miss in a spreadsheet, and makes it possible to communicate findings to non-technical stakeholders.

**2. When do you use a pie chart vs bar chart?**
A pie chart works only for showing part-to-whole relationships with a small number of categories (ideally 5 or fewer) where precise comparison isn't critical. A bar chart is better almost everywhere else — it's far easier to compare exact magnitudes across many categories, and it scales better as the number of categories grows.

**3. How do you make visualizations more engaging?**
Lead with the insight, not just the data — give each chart a title that states a finding rather than a generic label. Use color purposefully to highlight what matters instead of decorating everything. Cut unnecessary gridlines, 3D effects, and legends where they aren't needed, and keep one clear visual hierarchy per chart.

**4. What is data storytelling?**
It's the practice of combining data, visuals, and narrative to walk an audience through an insight the way a story has a beginning, middle, and end — context, finding, and so-what — rather than just dumping a set of charts and leaving the audience to interpret them.

**5. How do you avoid misleading visualizations?**
Always start bar chart y-axes at zero, keep scales consistent when comparing charts side by side, avoid 3D distortion, label axes clearly with units, and don't cherry-pick time windows that exaggerate a trend that doesn't hold over a longer period.

**6. What are best practices in dashboard design?**
Put the most important metric or KPI in the top-left where eyes land first, group related charts together, limit the color palette, avoid overcrowding a single screen, make filters/interactivity intuitive, and design for the audience's actual decision needs rather than showing every metric available.

**7. What tools have you used for visualization?**
For this task, Python (matplotlib) for chart creation and ReportLab for report assembly. Other common tools in this space include Tableau, Power BI, and Excel, each suited to different levels of interactivity and audience (Excel for quick analysis, Tableau/Power BI for shareable interactive dashboards).
