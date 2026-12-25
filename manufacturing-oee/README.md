# Manufacturing OEE analytics

I use Power BI to monitor equipment effectiveness, downtime, output and quality across manufacturing lines. This case study uses 90 synthetic line-day records.

![Data-derived interactive dashboard design](dashboard_preview.png)

**[Explore the interactive dashboard](dashboard.html)** — download the HTML file and open it in a browser. Use the filter and Reset button to explore the calculated views offline.

| KPI | Overall value |
|---|---:|
| Availability | 89.33% |
| Performance | 88.32% |
| Quality | 95.49% |
| Weighted OEE | 75.35% |

## Project files

- [Manufacturing.pbip](Manufacturing.pbip) and its [report definition](Manufacturing.Report/) and [semantic model](Manufacturing.SemanticModel/): source-controlled Power BI Project structure, including four KPI cards, line slicer and four charts.
- [Production dataset](production.csv), [Power Query](production_embedded.pq), [DAX measures](measures.dax).
- [Line-level output](oee_by_line.csv) and [daily output](oee_by_date.csv).
- [Dashboard design preview](dashboard_preview.png): calculated independently from the dataset, not a Power BI Desktop screenshot.

- [Portfolio report theme](Portfolio_Theme.json): optional navy, teal and blue palette for **View → Themes → Browse for themes** in Power BI Desktop.

## Opening and validating

Download the full folder (including the report and semantic-model folders). Open Manufacturing.pbip in a recent Power BI Desktop version with the enhanced project/report format supported. Refresh the model and compare values with the table above. The Power Query model embeds its synthetic records, so it does not depend on an absolute CSV file path. The PBIP, semantic model and PBIR visual field references were generated and checked structurally; native Desktop rendering and refresh have not been tested here. If the project is not accepted by a particular Desktop build, import production.csv, rename the table Production, map the fields to the names used in measures.dax, add the measures and recreate the report using the preview as a layout guide. Save a verified PBIX in Desktop.

OEE is weighted productive minutes / planned minutes. Availability = run/planned, performance = ideal production minutes/run, quality = good/total units. The provided synthetic data uses a constant ideal cycle time, so the product reconciles to weighted OEE.
